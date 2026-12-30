# poteto-factory · 土豆姐软件工厂

非官方个人整理，未获 Lauren Tan 背书。方法源自 Lauren Tan (@poteto) 的公开内容：pstack 技能包与 poteto.fyi 提示词体系。本仓库是中文收敛与一人公司降配版，不复制上游 playbook 正文。

一句话：先把「什么算对」写成可执行的证据门禁，再让便宜模型在门禁内并行生产；贵模型只负责判断、拆解和签收。每失败一次，把教训从提示词搬进环境。

## 为什么做这个

上游 pstack 是 60 个技能、22–23 套 playbook 的完整体系，适合团队；一人公司维护不起。本包按她自己的消融原则压缩：1 个路由主文件 + 8 套 playbook + 4 个模板，细节下沉 references 按需加载，每条规则带删除标准。

## 安装

把本目录放进你的 skills 目录（Muse / Cursor / Grokbot 等支持 SKILL.md 的环境）。首次使用先跑 /frame 对齐，日常默认 2 bot 配置（lead + 建造）。

## 用法

路由一图流：/frame 对齐 → /map 画地图 → /build 建造 → /prove 证明 → /harden 固化；/route 分档、/measure 度量、/handoff 夜班交接按需插入。
三个最常用套路：对齐→地图→证明；无证明不合并；错误只犯一次。夜班开工前过 6 要素清单（见 SKILL.md）。

## 结构

- `SKILL.md` 路由+门禁+硬规则+输出契约
- `references/playbooks.md` 8 套 playbook + 体系总结与取舍
- `references/templates.md` 任务简报/验证证据单/错误转规则单/夜班交接单
- `references/amplifier-vocab.md` 妄想目标句式、百倍优化模板、专业词汇速查
- `references/bot-map.md` Bot 团队地图与一人公司降配
- `references/self-tests.md` 10 条自测用例
- `references/source-digest.md` 信源清单与引用边界
- `examples/` 脱敏示例

## 与 pstack 的关系

上游：https://github.com/cursor/plugins/tree/main/pstack （MIT）。本包保留其结构纪律（主文件只路由、细节下沉、按需加载、消融删除、模型分层、验证闭环），规模收敛的理由是个人与小团队的维护成本。想要完整版请直接用上游。

## 署名与许可

方法与灵感来自 Lauren Tan (@poteto)：https://x.com/poteto 、https://poteto.fyi/prompts/ 。上游 MIT 声明见 NOTICE.md；本包原创部分（中文表达、8 套 playbook 合并方式、模板、句式库、词汇表、自测、降配方案）以 MIT 发布，见 LICENSE。
