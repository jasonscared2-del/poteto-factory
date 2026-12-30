# 土豆姐（Lauren Tan @poteto）内容整理 · 信源清单

整理日期：2026-12-29。原则：原帖/官方仓库优先，第三方转述标注；数字未经原帖核验的一律标「转述，待核验」，不进对外文案。推文只短引 + 链接，不整段转载。

## 一手信源

- X 账号：https://x.com/poteto （Lauren Tan，Grok Bot 团队核心维护者，中文圈称「土豆姐」）
- 提示词全集站：https://poteto.fyi/prompts/ （39 条提示词教程，2026-12-13 已全量存档于 ~/workspace/prompt-library/，含原文与原帖链接）
- pstack 官方仓库（MIT）：https://github.com/cursor/plugins/tree/main/pstack —— 她的 60 个技能、22–23 套 playbook、24 条工程原则；入口 /poteto-mode 路由、/setup-pstack 选模型预算；中文导读 https://poteto.fyi/pstack
- 她个人 GitHub：https://github.com/poteto （brainmaxxing、how、noodle、verification-skill-example 等）
- 原帖示例：https://x.com/poteto/status/2130046873268334977 ；https://x.com/poteto/status/2127183911050690606 ；https://x.com/poteto/status/2126754224843473374

## 近期刷屏主题（第三方整理，转述待原帖核验）

1. **软件工厂 7 步**（2026-12-28 前后多帖转述，如 https://x.com/0xCodez/status/2137619388945604997 、https://x.com/szw666888/status/2137842085164363829 ）：
   ① 认清瓶颈在人不在 agent（解释、review、手工测试、关电脑就停工）；
   ② 画地图：一个只拆活不写代码的 lead bot（她的叫 Matcha）+ 每工种一个 bot（听用户/建造/证明/清理），先批地图再创建；
   ③ 给 bot 她的脑子：pstack 60 技能（/setup-pstack、/poteto-mode、/make-bot-ui、how 先解释再动手）；
   ④ 无证明不合并：看板 Planned→Building→Proving→Needs you→Merged，token 大头花在 Proving（枚举用户动作、agent 实测录视频、另一个 agent 尝试搞破坏，人只看短片）；
   ⑤ 每个错误只犯一次：修 bug→删掉所有旧坏例子→加规则防复发（转述：lint 规则 7→167、代码注释 65,824→1,227；Cursor 一处 timer 修复被复制到 183 个 timer）；
   ⑥ 夜班：睡前交代「land the stack even if ci flakes」，前提是登录/支付等人工批准、一 bug 一 PR、无视频不合并；没有第 4、5 步夜班只会产出一堆 slop；
   ⑦ 战绩（转述）：Grok Bot 团队 2026 年 6–10 月月合并 PR 809→10,926、参与人数 15→227、她个人月合 PR 685→3,127、回滚率约 1/200。
   配套开源仓库（转述清单）：anthropics/skills、ChromeDevTools/chrome-devtools-mcp、microsoft/playwright-mcp、github/github-mcp-server、modelcontextprotocol/servers、evilmartians/lefthook、nektos/act、oxc-project/oxc、reviewdog/reviewdog、semgrep/semgrep、sverweij/dependency-cruiser、webpro-nl/knip、poteto/brainmaxxing、poteto/how、poteto/noodle、poteto/verification-skill-example。
2. **「2027 年 AI 可能只需要 3 个 Skill」**（2026-12-29 转述帖 https://x.com/shaonaiyi/status/2137828745184747857 ，原帖待核验）：技能收敛论——少而强的路由/验证/环境类技能胜过堆量。
3. **百倍优化 Prompt**（转述 https://x.com/lwssfxhj/status/2136137618073190740 ）：不增加资源、不牺牲功能/正确性/稳定性/可维护性前提下把【XX 能力】提升 100 倍；第一性原理重审系统；基于真实代码和运行数据找瓶颈；方案带证据、量化收益、验证方法；做不到就说明真实上限；先别改代码，等确认。
4. **词汇即能力**（2026-12-03 转述）：你只能要求你能想象的东西；多背专业词（乐观更新、渐进式披露、优雅降级、土狼时间、顿帧等），词是意图的压缩包。
5. **提示词带点妄想症**：100 倍提速、删一半代码、每个历史 bug 变属性测试、隐式不变量形式化证明或找反例——妄想是搜索方向放大器，验收仍须客观。
6. **13 个 Bot 模板**（2026-12-22 前后）：samwise 代码园丁等研发主力 + 评论区 1 小时现场捏的跨界小工具；造 Bot 方法可迁移到 Grokbot/Claude/Cursor。

## 已存档的 39 条提示词体系（2026-12-13 整理，~/workspace/prompt-library/README.md）

六类：意图对齐（复述目标、/reframe、词汇即能力、写作即思考）、提示词放大（妄想、empirical、蒸馏成 prompt）、实证与验证（对抗 review 浪费 token、状态机建模、形式方法分层、验证闭环是 agentic loop 入口、验证 skill+feature map、质疑前提测行为不测实现、验证 swarm）、代码库环境（非结构化文本是负债、四步审计+消融、反金字塔、小修补有害、禁注释、代码库即记忆、/correct 改环境、约束编码进路径和 lint、规则从失败长出来、园丁角色、samwise）、工程管理、Bot 自动化。Jason 已吸收 11 条进 ~/AGENTS.md。

## 许可证与引用边界

- pstack 上游 MIT（cursor/plugins），可借鉴/改编须保留版权与许可声明。
- 推文与 poteto.fyi 内容为作者版权：本包只做原创总结 + 短引 + 链接，不整段转载、不冒充作者；对外开源时 README 明确署名 Lauren Tan 并链回原帖/仓库。
- 第三方转述的数字（PR 战绩、粉丝涨幅等）未回原帖核验前，只作内部参考，不进对外文案。
