# OpenSpec Agent 契约

`openspec` CLI 的机器可读接口，已对照 `src/` 验证（capstone 审计，2026-06-11）。下文中的每种结构均依据产出该结构的代码记录。

## 1. 通用约定

- **每次调用输出一个 JSON 文档。** 在 `--json` 模式下，stdout 恰好承载一个 JSON 文档（2 空格缩进美化）。人类可读的说明文字、spinner 和 store 横幅输出到 stderr。
- **Store 横幅。** 在人类模式下，当根由 store 选择时，会向 stderr 打印 `Using OpenSpec root: <id> (<path>)`。JSON 模式下从不打印。
- **键名大小写因接口而异**（见已知不一致）：store/doctor/context 载荷使用 `snake_case`；工作流载荷（`status`、`instructions`、`new change`、`validate`、`list`）使用 `camelCase`，但内嵌的 `root` 对象除外，它始终使用 `store_id`。
- **可选键会被省略，而不是置为 null**，在大多数载荷中如此（例如 `root.store_id`、`member.path`）。使用显式 `null` 的例外会在各结构处单独说明（store doctor 的 `git.*`、失败载荷）。

## 2. 诊断信封

所有机器可读诊断（`StoreDiagnostic`）共享同一种信封结构：

```json
{
  "severity": "error" | "warning" | "info",
  "code": "snake_case_string",
  "message": "human sentence",
  "target": "dotted.surface (optional)",
  "fix": "one actionable sentence/command (optional)"
}
```

诊断出现在两个位置：**status 数组**（顶层或每个条目中的 `status: StoreDiagnostic[]`）用于健康检查发现；以及**抛出的错误**，在命令失败时被转换为单元素 `status` 数组。

## 3. 根选择与 `RootOutput`

所有解析根的命令（`list`、`show`、`validate`、`status`、`instructions`、`instructions apply`、`instructions archive`、`new change`、`archive`、`doctor`、`context`、`schemas`）都按同一优先级解析出一个 OpenSpec 根：

1. `--store <id>` → 已注册 store 的根（`source: "store"`）。
2. 否则，取最近的包含 `openspec/` 的祖先目录：规划形态 → `source: "nearest"`（`store:` 指针会被忽略，并在 stderr 给出警告）；仅含配置的目录且带有有效 `store:` 指针 → 该 store，`source: "declared"`。
3. 没有最近的根 + 设置了全局 `defaultStore`（`openspec config set defaultStore <id>`）→ 该 store，`source: "global_default"`；过期的 id 会以底层 store 错误失败，并附带一个指明 `openspec config unset defaultStore` 的 `fix`。
4. 没有最近的根、没有默认值 + 存在已注册 store → 错误 `no_root_with_registered_stores`。
5. 没有根、没有默认值、没有 store：命令可将 cwd 视为 `source: "implicit"`；而 `doctor`、`context`、`list` 和批量 `validate` 会以 `no_openspec_root` 失败。`list` 为带有 `openspec/project.md` 的遗留项目保留隐式回退。

成功的 JSON 载荷通常会内嵌根；成功的 `schemas --json` 则有意保持 §4.13 中记录的兼容性裸数组：

```json
"root": { "path": "/abs/path", "source": "store" | "declared" | "global_default" | "nearest" | "implicit", "store_id": "id (only when store-selected)" }
```

**根失败契约**：在 JSON 模式下，解析失败会向 stdout 打印 `{ ...commandNullShape, "status": [diagnostic] }` 并以 1 退出。

## 4. 命令 JSON 结构

### 4.1 `list --json`
`{ "changes": [ { "name", "completedTasks", "totalTasks", "lastModified", "status": "no-tasks"|"complete"|"in-progress", "nested"?: ["<area>/<name>", ...] } ], "warnings"?: [ { "code", "name", "nested", "message" } ], "root": RootOutput }` —— 注意此处每个 change 的 `status` 是字符串枚举。`--specs`：`{ "specs": [ { "id", "requirementCount" } ], "root" }`。

`warnings`（为空时省略）报告 `changes/` 下不是 change 的目录。目前唯一的 code 是 `nested_change_directory`：一个包裹 change 目录的命名空间文件夹，OpenSpec 无法寻址它，因为 change 始终是 `changes/` 下的直接子目录。同一条目会在被列出的 change 上携带 `nested`，此时该 change 的 `status` 没有意义。不要把这样的条目当作 change；报告该消息并保持这些目录不动。

### 4.2 `show <item> --json`
Change：`{ "id", "title", "deltaCount", "deltas": [...], "root" }`。Spec：`{ "id", "title", "overview", "requirementCount", "requirements": [...], "metadata": { "version", "format", "sourcePath"? }, "root" }`。requirement（无论在 spec 中还是在 change delta 的 `requirement`/`requirements` 中）为 `{ "name", "text", "scenarios": [ { "name", "rawText" } ] }`。requirement 的 `name` 是其标题去掉 `Requirement:` 和结尾的 `#` 串后的内容，即 archive 用来匹配 MODIFIED/REMOVED/RENAMED 条目的确切名称。scenario 的 `name` 是其四级标题去掉 `Scenario:` 和结尾的 `#` 串后的内容，即 MODIFIED 场景丢失检查所比较的名称。

### 4.3 `validate --json`
`{ "items": [ { "id", "type": "change"|"spec", "valid", "issues": [ { "level", "path", "message", "line"?, "column"? } ], "durationMs" } ], "summary": { "totals": {items,passed,failed}, "byType": {...} }, "version": "1.0", "root" }`。任一条目失败时以 1 退出。

### 4.4 `status --json`
`{ "changeName", "schemaName", "planningHome"?: { "kind", "root", "changesDir", "defaultSchema" }, "changeRoot", "artifactPaths": { "<id>": {outputPath, resolvedOutputPath, existingOutputPaths} }, "nextSteps": ["..."], "actionContext": { "mode": "repo-local", "sourceOfTruth": "repo", "planningArtifacts", "linkedContext", "allowedEditRoots", "requiresAffectedAreaSelection", "constraints" }, "isPlanningComplete", "isComplete", "applyRequires", "artifacts": [ {id, outputPath, status: "done"|"skipped"|"ready"|"blocked", requires, missingDeps?} ], "root" }`。对于由 store 选择的根，当当前路径上最近的项目是仅含配置的根且其 `store:` 指针指向该 store 时，`allowedEditRoots` 为 `[<declaring project>, <store>]`，否则为 `[<store>]`（包括全局 `defaultStore`），并附带一条约束，告知 agent 询问要编辑哪个仓库。OpenSpec 不会把 store 的任务路由到仓库，因此声明项目就是当前项目，而不是该 change 触及的每个仓库。`isPlanningComplete` 表示每个未被跳过的规划 artifact 都存在；被跳过的 artifact 视为已满足而无需创建。它不表示实现任务已完成。`isComplete` 作为兼容别名保留，值相同。每个 artifact 的 `requires` 是其直接依赖 id（在所有 status 中都存在，因此即使 artifact 为 `done` 也能计算传递依赖集）；`missingDeps` 仅在 `blocked` 时出现。`artifacts` 数组按依赖顺序排列，schema 的 `artifacts:` 声明顺序用于打破同时变为 ready 的 artifact 之间的平局（绝不按字母顺序），因此第一个 `ready` 条目就是下一个要写的 artifact；`missingDeps` 使用同样的顺序。`"skipped"` 标记的是这样一个 artifact：其 `generates` 路径位于 `specs/` 下，且该 change 的 `.openspec.yaml` 声明了 `skip_specs: true`；它满足依赖但不得创建。没有活动 change 时：`{ "changes": [], "message", "root" }`，退出码 0。

`--all`（批量，与 `--change` 互斥 —— 同时使用会报错，并返回 `{ "changes": [], "root": null, "status": [d] }` 空结构）：`{ "changes": [ <per-change status object, no per-change root>, ... ], "root" }`，按 change 名称排序。加载失败的 change 会在原位置贡献 `{ "changeName", "status": [d] }`；扫描继续，保留完整信封，并在文本和 JSON 模式下都以 1 退出。无效的 `--schema` 会使整个调用以空结构失败，即使不存在任何 change。

### 4.5 `instructions <artifact> --json`
`{ "changeName", "artifactId", "schemaName", "changeDir", "planningHome"?, "outputPath", "resolvedOutputPath", "existingOutputPaths", "description", "instruction"?, "context"?, "rules"?, "references"?: ReferenceIndexEntry[], "skipped"?, "warning"?, "template", "dependencies": [{id,done,path,description,skipped?}], "unlocks", "root" }`。`unlocks` 列出该 artifact 使其变为 ready 的 artifact，按 schema 的声明顺序排列（与 `status` 推荐它们的顺序相同）。当 change 声明了 `skip_specs: true` 且该 artifact 被跳过时，会出现 `"skipped": true`（并带 `"warning"`）—— 不要创建其文件。带有 `skipped: true` 的依赖条目无需文件即视为满足 —— 不要尝试读取其路径。

`ReferenceIndexEntry`：`{ "store_id", "root"?, "specs"?: [{id,summary}], "fetch"?, "status": [] }` —— 已解析的条目携带 root/specs/fetch；未解析的条目携带 store_id + 警告 status。索引上限为 50KB（`reference_index_truncated`）。

### 4.6 `instructions apply --json`
`{ "changeName", "changeDir", "schemaName", "contextFiles": { "<artifactId>": ["/abs", ...] }, "progress": {total,complete,remaining}, "trackingFiles": ["/abs", ...], "tasks": [{id,description,done,sourcePath,line}], "taskTrackingConfigured", "unavailableTrackingFiles"?: [{path,reason}], "state": "blocked"|"all_done"|"ready", "missingArtifacts"?, "missingPrerequisites"?, "warnings"?, "instruction", "references"?, "context"?, "operationGuidance"?, "root" }`。`trackingFiles` 是每个保存该 change 被跟踪任务的现有文件的绝对路径，每个文件只出现一次：在那里读取任务并在那里勾选。当 schema 不跟踪任何任务（`taskTrackingConfigured: false`）或尚无被跟踪文件时，它为空。无法读取的被跟踪文件仍会被列出，同时也会出现在 `unavailableTrackingFiles` 中并附带原因；`progress` 只统计可读取的文件。**`tasks` 已弃用**，将在下一个主版本中移除（[#2487](https://github.com/Fission-AI/OpenSpec/issues/2487)）：请使用 `trackingFiles` 获取任务，使用 `progress` 获取计数。在此之前它原样返回。`missingArtifacts` 是 apply 阻塞所依赖的内容（schema 的 `apply.requires`）；`missingPrerequisites` 是 apply 运行前仍需构建的所有内容，按构建顺序排列 —— 即这些 requires 的传递闭包，因此可能是更长的列表。`warnings` 列出 change 本身非阻塞的问题 —— 目前是：一个已可实施但没有 delta spec 且没有 `skip_specs: true` 的 change，即 `openspec validate` 会拒绝的状态。两个可选的根字段（`context`、`operationGuidance`）在每次调用时都从所选根读取。`context` 是必需的提示级输入，其相关项目事实、约定和约束必须被应用；`operationGuidance` 是建议性输入，其条目仅在适用且与内置工作流兼容时才被遵循。两者都与状态、任务、进度、上下文文件和内置指令保持分离。

### 4.7 `instructions archive --json`
`{ "changeName", "context"?, "operationGuidance"?, "root" }`。要求在解析出的 repo/store 根中存在有效的 `--change`，并使用与 apply 相同的必需上下文/建议性指导语义。这是一个只读的运行时输入接口：它不返回静态 archive 工作流，不检查或合并 delta spec，不写入主 spec，也不移动 change。

### 4.8 `new change <name> --json`
成功：`{ "change": { "id", "path", "metadataPath", "schema" }, "root" }`。失败：`{ "change": null, "status": [d] }`，退出码 1。

### 4.9 `archive <name> --json`
成功：`{ "archive": { "change", "archivedAs": "YYYY-MM-DD-name", "path", "specsUpdated", "totals"?, "warnings"? }, "root" }`。失败：`{ "archive": null, "root"?, "status": [d] }`，退出码 1。`specsUpdated` 仅当至少写入或退役了一个 spec 文件时才为 true（某个 capability 的最后一个 requirement 被该 change 移除时，其 spec 会被删除，这要求 change 的 `.openspec.yaml` 中设置 `retire_capabilities: true`；每次退役都会在 `warnings` 中列出，仅当该 spec 位于调用者的检出目录中时才附带可粘贴的 Git 恢复命令）；已同步的 change 归档时所有计数为零，跳过的项列在 `warnings` 中。JSON 模式严格非交互：每个提示点都会变成一个 `archive_*` code。

- **`archive: null`**：命令失败。这并不保证文件未发生变化。
- **`archive_retirement_cleanup_failed`**：change 已归档，但退役备份验证或清理失败。列出的备份路径可能已改变或消失。消息还可能报告由失败的回退复制清理留下的暂存源文件。清理前请检查当前归档和所有报告的恢复路径。保留任何需要的内容。重试 archive 不会清理这些路径。
- **`archive_error`**：回退诊断不指明文件是否发生变化。重试前请检查 change、归档和受影响的 spec。

### 4.10 `doctor --json`
`{ "root": { "path", "source", "store_id"?, "healthy", "status": [] }, "store": { "id", "metadata": {present,valid,remote?}, "origin_url"?, "drift"?: {ahead,behind}, "status": [] } | null, "references": [...], "status": [] }`。`drift`（仅对具有上游跟踪引用的 git 支持的 store 检出存在）是相对于上次获取的上游而非实时远程的 ahead/behind 计数。任何严重级别的健康检查发现都以 0 退出。失败载荷：`{ "root": null, "store": null, "references": [], "status": [d] }`，退出码 1。

### 4.11 `context --json`
`{ "root": { "path", "source", "store_id"?, "role": "openspec_root" }, "members": [ { "role": "referenced_store", "id", "path"?, "remote"?, "fetch"?, "status": [] } ], "status": [] }`。AVAILABLE = path 存在且 status 为空。`--code-workspace <path>` 写入 `{folders:[{name,path}]}`（仅可用的被引用 store，带 `ref:` 前缀）；在 JSON 模式下，写入在打印之前执行，因此即使写入失败 stdout 也恰好包含一个文档。失败：`{ "root": null, "members": [], "status": [d] }`，退出码 1。

### 4.12 `store ... --json`
setup/register：`{ "store": {id, root, metadata_path?}, "registry": {path, registered, already_registered}, "git": {is_repository, initialized, committed}, "created_files": [], "status": [] }`。unregister/remove：`{ "store", "registry": {path, removed}, "files": {deleted, deleted_path, left_on_disk}, "status": [] }`。list：`{ "stores": [{id, root}], "status": [] }`。doctor：`{ "stores": [ { id, root, metadata_path?, openspec_root: {...healthy, status}, metadata: {present, valid, id?, remote}, git: {is_repository, has_commits, has_uncommitted_changes, has_remote, origin_url}, status } ], "status": [] }`（`null` = 未知/未探测）。健康检查发现以 0 退出；失败以 1 退出并返回匹配的空结构。提示取消以 130 退出。

### 4.13 `schemas --json` / `templates --json`
`schemas`：成功时仍为裸数组 `[ {name, description, artifacts, source} ]`；它解析规范的根选择优先级并接受 `--store <id>`。根选择失败：`{ "schemas": [], "root": null, "status": [d] }`，退出码 1。`templates`：键控对象 `{ "<artifactId>": {path, source} }`，仍基于 cwd，没有 root/status 键。

## 5. 退出码契约

| 情况 | 退出码 | Stdout |
|---|---|---|
| 成功，包括健康检查发现（doctor/context/store doctor） | 0 | 载荷 |
| `--json` 模式下的命令失败 | 1 | 一个 JSON 文档，含 `status: [d]` 和该命令的空结构 |
| `validate` 存在失败条目 | 1 | 完整报告 |
| 提示取消（`store` 组，人类模式） | 130 | 仅 stderr |

## 6. 诊断 code 目录

### 解析
`no_openspec_root`、`no_root_with_registered_stores`、`no_registered_stores`、`unknown_store`、`store_identity_mismatch`、`unhealthy_store_root`、`store_path_not_supported`、`invalid_store_pointer`、`initiative_option_removed`、`areas_option_removed`；透传：`invalid_store_id`、`invalid_store_registry`、`invalid_store_metadata`。

### OpenSpec 根健康（error，无 fix）
`openspec_store_root_missing`、`openspec_store_root_not_directory`、`openspec_root_missing`、`openspec_root_not_directory`、`openspec_config_missing`、`openspec_config_not_file`、`openspec_specs_not_directory`、`openspec_changes_not_directory`、`openspec_archive_not_directory`。在 stores beta 期间，健康的根中 `openspec/specs/`、`openspec/changes/` 和 `openspec/changes/archive/` 可以不存在；只有当它们存在但不是目录时才是健康错误。

### Store 注册表/身份/状态
`invalid_store_id`、`invalid_store_registry`、`invalid_store_metadata`、`store_registry_busy`、`store_not_found`、`no_store_registry`、`store_registry_changed`、`store_metadata_missing`、`store_metadata_id_mismatch`、`store_metadata_invalid`、`store_id_conflict`、`store_path_conflict`、`store_already_registered`（info）。

### Store setup/register/remove
`store_setup_id_required`、`store_setup_path_required`、`store_setup_path_not_directory`、`store_setup_inside_git_repo`、`store_setup_non_empty_directory`、`store_setup_cancelled`、`store_path_required`、`store_path_missing`、`store_path_not_directory`、`store_root_pointer_declared`、`store_register_root_unhealthy`、`store_register_identity_confirmation_required`、`store_register_cancelled`、`store_remote_empty`、`store_remote_requires_hand_edit`、`store_remove_confirmation_required`、`store_remove_cancelled`、`store_remove_path_not_directory`、`store_remove_metadata_missing`、`store_remove_contains_registered_store`、`store_root_missing`（remove 中为 warning，doctor 中为 error）、`store_root_not_directory`。

### Store git
`store_git_init_failed`、`store_git_identity_missing`、`store_git_commit_failed`、`store_git_no_commits`（warning）、`store_clone_fragile_directories`（warning）、`store_remote_divergence`（info，doctor）、`store_checkout_drift`（info，doctor）。

### 引用（warning）
`reference_invalid_id`、`reference_registry_unreadable`、`reference_unresolved`、`reference_root_unhealthy`、`reference_index_truncated`。

### 关系（warning；doctor；context 仅保留注册表相关的那一个）
`relationship_registry_unreadable`、`root_pointer_ignored`、`root_pointer_invalid`、`pointer_declarations_inert`。

### Archive（JSON 模式）
`archive_change_name_required`、`archive_change_not_found`、`archive_change_symlink`、`archive_validation_failed`、`archive_confirmation_required`、`archive_tasks_incomplete`、`archive_spec_update_failed`、`archive_spec_validation_failed`、`archive_target_exists`、`archive_retirement_cleanup_failed`、`archive_error`。

### Context 写入
`context_file_exists`、`context_output_dir_missing`。

### 回退
`doctor_failed`、`context_failed`、`store_error`、`change_error`、`archive_error`。

## 已知不一致

由 capstone 审计记录；已发布键的重命名属于产品决策，推迟到本版本之后：

1. ~~在 `--json` 模式下，若干失败路径只打印 stderr 而没有 JSON 文档。~~ 已在 capstone gauntlet 轮次中修复：`show`/`validate` 的未知和歧义条目会输出 `{status:[{code: unknown_item | ambiguous_item, ...}]}`；`status`/`instructions`/`list`/`show`/`validate` 中抛出的错误会经由 JSON 感知的失败辅助函数路由（该命令的空结构 + `status`）；`store <unknown subcommand> --json` 输出 `{status:[{code: unknown_store_subcommand}]}`；`list` 在解析失败时携带其 `{changes|specs: [], root: null}` 空结构。
2. `store_root_missing` 以两种严重级别发出（remove 中为 warning，store doctor 中为 error）—— 取决于上下文，上文已记录。
3. snake_case（store 家族）与 camelCase（工作流家族）的键名大小写；`root.store_id` 在所有地方都是 snake_case。
4. src 中存在四个并行的信封类型声明；archive 诊断从不携带 `target`。
5. `list --json` 将 `status` 键复用为每个 change 的字符串枚举。
6. 只有 `validate` 输出携带 `version` 字段。
7. `templates` 忽略根选择（基于 cwd，无 `--store`）。
8. 已弃用的名词形式（`change`/`spec` 子命令）输出不带信封的载荷，没有 `root`/`status`。
