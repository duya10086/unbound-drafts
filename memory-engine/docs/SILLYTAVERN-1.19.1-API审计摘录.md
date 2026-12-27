# SillyTavern 1.19.1 API 审计摘录（记忆引擎归档）

本文件与归档代码一起保存。它记录原实现依赖的宿主接口，不表示当前插件仍会调用这些接口。

## 原实现依赖

- 扩展上下文：`globalThis.SillyTavern?.getContext?.()`
- 事件总线：`context.eventSource`
- 会话事件：`CHAT_CHANGED`、`CHAT_CREATED`、`MESSAGE_SENT`、`MESSAGE_RECEIVED`、`MESSAGE_EDITED`、`MESSAGE_UPDATED`、`MESSAGE_DELETED`、`MESSAGE_SWIPED`、`MESSAGE_SWIPE_DELETED`
- 提示词钩子：`CHAT_COMPLETION_PROMPT_READY`
- 当前会话稳定标识：`context.getCurrentChatId?.()` 或 `context.chatId`
- 会话元数据：`context.chatMetadata` 与 `context.saveMetadata()`
- IndexedDB：数据库 `unbound-memory-st-1191`，对象仓库 `kv`
- 扩展全局存储与会话元数据中的快照指针用于复制会话继承。

## 原实现的数据安全措施

- 每个会话独立数据库，并校验 chatId。
- 复制会话通过不可变快照建立独立副本。
- 基础快照与增量快照组成有界快照链。
- 批量记忆操作使用工作副本实现逻辑原子提交。
- 对聊天编辑、删除和 Swipe 变化标记相关记录待核对。
- 机器协议块在进入下一轮模型上下文前清理。

## 隔离后的现状

当前插件入口不再导入记忆核心、快照链或记忆协议模块；不再绑定记忆事件，不再打开 IndexedDB，不再执行记忆检索或注入。仅保留一个轻量的旧协议块清理兼容函数，防止旧聊天记录中的机器数据块重新进入模型上下文。

## 数据保留

当前代码调整不触碰 `unbound-memory-st-1191` 数据库。数据库仍留在用户浏览器本地，归档代码不包含用户本地记忆数据。