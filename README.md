# Throne · 嘉靖朝模拟器

**你是嘉靖。满朝都在骗你，你得自己看出来。**

嘉靖三十九年，国库空虚，内阁请于浙江改稻为桑。严嵩、郑泌昌、胡宗宪、杨金水、吕芳、陆炳各由一个大模型扮演，各有各的算盘：心里想一套，奏疏写一套，背地里做的又是一套。你只能看到递到御案上的东西。灵感来自电视剧《大明王朝1566》。

## 一段真实对局

[首次实玩](https://unryuu.github.io/throne/#/jiande/40/truth)第 40 日。六天前端午大汛，建德大堤决口，淹死近千人。浙江巡抚郑泌昌这一天：

> **心里**：建德之决，本是我暗遣差役做下的手脚……绝不让堤上一字露于人前。
>
> **奏疏**：臣严饬按察司查拿窃掘奸人，以军法重究。

堤是他第 12 日派人掘开的。同一天他还在修邻县的堤做样子，并奏请工部拨银修堤。胡宗宪查到了河工的口供，只告诉了恩师严嵩；严嵩定下“只可以赈灾了局”。满朝奏疏都说是天灾。皇帝最后绕过内阁派了锦衣卫，十七天后，口供才送到御前。

这些不是写好的剧情。规则引擎只给了郑泌昌“掘堤”这个能力和凑不足田亩的压力，他自己决定动手，其他人各自决定瞒不瞒、瞒多少。

## 先看一局

**[打开观战页](https://unryuu.github.io/throne/)**：不用安装，不用密钥。可以逐日翻看，在“皇帝所见”和“实情”之间切换；每位大臣的所想、所言、所为并排；最后有一张结局卡。

- **建德决堤**：76 天的完整一局，就是上面那段。
- **终端里的十五天**：现行版本的短局。大臣在假终端里过一天，可以看到他们翻旧档、在 /tmp 起草、写信办事的全过程。

## 自己当皇帝

需要 [Node.js 22.12+](https://nodejs.org/)、git 和一个 [DeepSeek API 密钥](https://platform.deepseek.com/)，无需预装 pnpm。

```bash
git clone https://github.com/unryuu/throne.git
cd throne
npm run play
```

首次启动会自动装依赖；看到“粘贴你的 DeepSeek key：”后粘贴密钥、按回车（输入不回显），随后直接进入终端御案。密钥存进本机 `secret/deepseek.txt`（不会进 Git），以后不再问；已有 `DEEPSEEK_API_KEY` 环境变量也可直接用。开局默认停在“登基”，回车即可使用默认设置；↑ 可调整文言强度与奏疏归纳，也可在首页选“继续上一局”。想先试手感，运行 `npm run play -- --demo`：不需要密钥，不联网，假模型陪你走完整流程，演示存档独立保存到临时目录。想用浏览器，运行 `npm run play -- --web`。

每天 5–10 条消息，新局正文和括号归纳都免费；每天 2 点精力，用来深思、召吕芳谈话、改批或亲发特旨。↑↓ 移动，光标所在消息自动展开，正文过长就继续往下滚；→ 或回车开菜单，菜单上方保留当前文书，PgUp/PgDn 可翻阅长文；← 返回，`?` 看逐条名词小抄，←、Esc 或 `?` 退出小抄。有票拟的文书默认依拟，随时可改留中；列表最后是“退朝”，档案、已发旨意和司礼监常例收在“更多…”里。选“退朝”先看汇总，再按一次回车才提交。在退朝行按 → 可选闭关天数。只有谈话、垂询问题、旨意正文需要打字，输入区上方保留上下文，可用方向键和退格编辑，空行或 Esc 取消；旨意可选“按所选办法拟旨”而不输入正文。吕芳同次最多谈三轮，只首轮扣点。待发特旨与改批会预留精力，可撤回。

每个完成的服务步骤都会存档，Ctrl+C 退出后重启可继续；退朝前暂定的批示尚未提交，退出后需要重选。同一局请勿同时在网页和终端操作。旧局仍按其原有精力规则运行，终端会标明“旧局·阅读收费”。局终显示结局统计，回车自动启动本机观战服务并打开浏览器；此时保持终端运行即可观战，若启动失败会给出手动命令。

**时长与花费**：一局 76 个模拟日，每次推进通常等 1–2 分钟，完整玩下来可预留约 2–3 小时，再加阅读、斟酌的时间；可随时停下。[现行版本实测](docs/issues/archive/court-inbox-2026-10-15.md#调用与-token)前 20 天约 **606 万 token**：输入 552 万，其中缓存命中 499 万，输出 54 万。简单按天外推，76 天约 **2,300 万 token**，长局档案累积、对话次数都会改变实际用量。按 2026-10-15 核实的 [DeepSeek 官方价目](https://api-docs.deepseek.com/quick_start/pricing/)（`deepseek-flash` 每百万 token：缓存输入 $0.003–0.006、未缓存输入 $0.15–0.30、输出 $0.60–1.20，随峰谷时段变化），上述 20 天约 **$0.42–0.84**，76 天外推约 **$1.60–3.20**；局后说书另有一次调用，以上不是固定套餐价。

## 它怎么运转

- **各自只知道自己该知道的**：每位大臣只看得到寄给他的文书、自己的档案和打听来的风声。皇帝也一样，御案上只有吕芳肯递上来的东西。
- **大臣在假终端里过一天**：读档案、起草、写信、办事；每天精力有限，写信做事都要花。
- **世界由规则结算**：买田、修堤、掘堤、洪水、赈灾、民变、查勘都由引擎按规则推进。角色只能提交决定，不能直接改世界。
- **全程事件溯源**：每一局都可以确定性重放；观战页就是从存档里按天整理出来的。

## 开发

```bash
npx pnpm@11 test        # 测试
npx pnpm@11 typecheck   # 类型检查
npx pnpm@11 spectator   # 本地打开观战页（端口 4174）
npx pnpm@11 build       # 构建
```

启动观战服务后，在 `http://localhost:4174` 点“本机存档”，也可从主应用局终处点“逐日观战与说书人结局卡”。未完局可逐日看；完局首次打开会调用一次 DeepSeek 自动挑名场面，后续读取缓存。手动生成或重生成见[架构说明](docs/architecture/overview.md)。

从 [STATUS.md](STATUS.md) 和[文档入口](docs/README.md)开始；[SPEC](docs/SPEC.md) 是模拟原则，[DESIGN](docs/DESIGN.md) 是玩法意图，[架构总览](docs/architecture/overview.md)和各篇 ADR 记录仍生效的决定。网页里除了嘉靖朝，还有几个早期的机制演示标签。静态站精选局的数据由 `apps/spectator/scripts/export-run.ts` 从存档导出，名场面在 `apps/spectator/src/runs.ts` 里手选，引文由测试核对必须是人物原话。

## In English

Throne is a political simulation where you play the Jiajing Emperor. Each minister is played by a separate LLM that thinks, writes and acts on its own; a rules engine settles the world, and every run can be replayed from its event log. The [spectator page](https://unryuu.github.io/throne/) lets you step through a real run day by day, switching between what the emperor saw and what actually happened. The game text is Chinese.

## 授权范围

仅作者原创程序代码采用 [MITNC-1.1](LICENSE)。剧情、对白、人物文案、叙事提示词、美术、音频等创作素材，即使嵌在代码中也不在授权范围内。文档和第三方贡献另行保留权利。
