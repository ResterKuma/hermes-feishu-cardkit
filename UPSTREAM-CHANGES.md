# 基于 hermes-lark-streaming 的修改说明

> **上游来源**：[Aowen-Nowor/hermes-lark-streaming](https://gitee.com/Aowen-Nowor/hermes-lark-streaming)
> **基准 commit**：`ff4b53f` "fix: 上下文加载占位提示 + 拆卡保留式封卡顺序修正"
> **本仓库维护者**：[ResterKuma](https://github.com/ResterKuma)
> **快照日期**：2026-06-12

## 本仓库相对上游的改动总览

```
hermes_lark_streaming/cardkit.py                 | 139 ++++++++++++++++++----
hermes_lark_streaming/cardkit_i18n.py            |   3 +-
hermes_lark_streaming/config.py                  |   3 +-
hermes_lark_streaming/controller.py              |   1 +
hermes_lark_streaming/controller_linear_mixin.py |  42 +++++++-
hermes_lark_streaming/monkey_patch.py            |  16 +++
hermes_lark_streaming/plugin.py                  |  88 ++++++++++++++
7 files changed, 264 insertions(+), 28 deletions(-)
```

## 详细改动

### 1. `plugin.py` (+88 行) — Shutdown Finalize Hook

新增 `_finalize_all_streaming_cards_on_shutdown()`，通过 `atexit` 注册：
- gateway 关停时遍历全局 `StreamCardController._sessions`
- 对 IDLE/CREATING/STREAMING 等非终态会话执行 finalize
- 显示 `⏹️ Gateway 已重启` 状态横幅

**修复的 Bug**：
- 卡片在 streaming 状态下文字不能选中复制
- gateway 重启后悬空卡片不会自动关闭
- 重启后新消息会回退到 IM PATCH 模式，丢失流式动画

### 2. `cardkit.py` (+139 行) — Status Banner + 颜文字思考动画

- 新增 `_STATUS_ELEMENT_ID = "status_banner"` 状态横幅元素
- 新增 `first_token` 首字延迟指标显示
- 新增 `THINKING_FACES` 颜文字池：`(◉_◉) (⌒_⌒;) (●_●) (❁´◡`❁) (๑•́ω•̀๑) (◔_◔) (•‿•) (⊙_⊙)`
- 新增 `THINKING_VERBS_CN`：思考中/分析中/查资料中/仔细想想/在脑内搜索/推敲中/运筹帷幄/逻辑推理
- 新增 `_STATUS_ICONS` 工具图标映射（30+ 工具）：read📖 / write✏️ / search🔍 / terminal💻 / browser🌍 / skill📦 / vision👁️ / delegate🤖 等
- 新增 `_STATUS_ACTIONS` 工具→动作描述映射

### 3. `controller_linear_mixin.py` (+42 行) — Linear 模式适配
配合新的 status banner 与 finalize 流程做线性渲染适配。

### 4. `monkey_patch.py` (+16 行) — Lifecycle Fix
gateway shutdown 阶段的猴补丁修复，配合 plugin.py 的 atexit 钩子。

### 5. 微调
- `cardkit_i18n.py` — 新增 `first_token` i18n 文案
- `config.py` — 新增配置项
- `controller.py` — 1 行集成 status banner

## 与上游同步

本仓库为下游定制快照，**不向上游回推**。需要上游最新功能时：

```bash
git remote add upstream https://gitee.com/Aowen-Nowor/hermes-lark-streaming.git
git fetch upstream
git merge upstream/main  # 手动解决与定制改动的冲突
```

## License

继承上游 MIT License（见 [LICENSE](LICENSE)）。
