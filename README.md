# ui-agent

UI/UX 设计师 (UI Designer) —— 视觉稿、交互设计、无障碍设计。Hermes Crew 五人虚拟团队里的一环。

## 这是什么

本仓库是从 [hermes-crew](https://github.com/zzyet/hermes-crew)（Product / Architect / Developer / QA / UI 五个 agent 的 monorepo 模板）拆分出来的独立仓库，包含这个 agent 完整的 `HERMES_HOME`：

```
ui-agent/
├── SOUL.md          人设文档：核心职责 / 输入契约 / 交付物 / 工作方式 / 红线
├── config.yaml       机器配置：模型 / personality 提示词 / 知识注入 / 输出模板 / 技能
├── .env               这个 agent 专属凭证（gitignored，需要自己创建，参考 .env.example）
├── knowledge/         项目背景知识，每次会话自动加载
├── templates/         强制输出格式
├── skills/            方法论技能包
├── MEMORY.md         Hermes 的持久记忆（运行后自动出现）
└── USER.md            Hermes 记录的用户画像（运行后自动出现）
```

## 怎么跑

这个仓库本身不能单独启动——运行时来自 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)，编排（docker-compose、网络、和其余 4 个 agent 的挂载配置）在 `hermes-crew` 仓库里。把这个目录作为对应 service 的挂载源（`./ui-agent:/opt/data`）即可，具体步骤见 hermes-crew 的 README。

## 关于 knowledge/product-brief.md、knowledge/handoff-protocol.md、templates/knowledge-update.md

在 hermes-crew monorepo 里，这三份文件是软链接到 `shared/`，5 个 agent 共用一份、改一处全员同步。拆成独立仓库后没有 `shared/` 可链接，这里存的是**实体拷贝**——改动这几份协议或背景知识时，需要手动同步到其余 4 个 agent 仓库，不会自动生效。
