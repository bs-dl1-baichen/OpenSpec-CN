# 存储

> 多仓库存储背后的文件：registry.yaml 和 store.yaml，以及命令使用哪个根目录。

<!-- 骨架：仅标题。与 multi-repo 组一样处于 Beta。由机器维护而非手工编辑；记录在此以便读者检查和修复。概念和工作流位于 multi-repo/stores.md。根目录解析是 src/core/root-selection.ts 中的约定：--store 标志，否则最近的祖先 openspec/，否则仅含配置的 openspec/ 的 store: 指针，否则全局 defaultStore，否则报错。本页负责整条阶梯，包括日常情况（最近的 openspec/ 胜出）；该组的概览只链接到这里。位置（store/foundation.ts）：registry.yaml 位于 <dataDir>/stores/（~/.local/share/openspec/stores/）；store.yaml 位于每个检出目录内的 .openspec-store/store.yaml。术语表中的"OpenSpec 根目录"一行链接到这里。 -->

## registry.yaml

## store.yaml

## 位置

## 根目录解析
