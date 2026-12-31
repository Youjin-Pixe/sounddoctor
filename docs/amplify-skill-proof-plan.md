# Amplify Your Ideas — Agent Toolkit skill 使用证明与部署计划（SoundDoctor）

> 查证日期：2027-01-01（Asia/Shanghai）。状态：**只查未部署、未绑卡、未登录 AWS 账号核实**。
> 本机当前无 AWS CLI（`aws: command not found`），所以下文命令均为待执行步骤，不是已完成记录。

## 0. 先纠正一个关键前提：比赛要的是新版 Amplify（Gen 3），不是 Gen 2

- 比赛页原文要求：用 **new AWS Amplify** 建 web app、部署在 Amplify free tier、且
  “Proof that the Amplify skill was installed in the AWS Agent Toolkit, and used to build your app”。
  来源：[比赛页（Rules tab）](https://builder.aws.com/build/hackathons/f6996585-e410-3e91-911c-cffaf779e7ae/amplify-your-ideas?tab=rules)
- 官方文档明确：**AWS Amplify (Amplify Gen 3)** 是现行版，hosting + Postgres + sign-in 一体，
  CLI 是 AWS CLI v2 内的 `aws amplifygen3`；Gen 2 是上一代（`npx ampx` + `amplify/backend.ts`）。
  来源：[Getting started - AWS Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- 因此 SoundDoctor 现有材料里的 Gen 2 口径需要改：
  - `docs/README.md` 写的是 “Amplify Gen 2 backend as code / AppSync / DynamoDB / `npx ampx sandbox`”，
    与比赛的 Gen 3 路径不一致，提交前必须改写（本计划不改它，只标注）。
  - 根目录 `amplify.yml`（`baseDirectory: app`）是旧 Amplify Hosting 的构建规格，Gen 3 用的是
    仓根 `amplify.jsonc`；`amplify.yml` 只在走旧 Hosting 兜底路径时才有用（见 §5 路径 C）。
  - 当前仓内实际只有静态站 `app/index.html`，没有 `amplify/` 后端目录，所以 `ampx` 现在无事可做，
    强行跑只会新建后端资源。静态站走 Gen 3 `--prebuilt` 即可，不需要后端。

## 1. 比赛交付清单（官方页，2027-01-01 抓取）

每份提交必须含：

1. **Agent Toolkit 证明**：Amplify skill 已安装且被用来建 app（本文主题）。
2. **Amplify 部署**：web app 部署在 AWS Amplify、建在 free tier 上。
3. **Live app**：评审期间任何人可达的公开 URL，不在线不进评审。
4. **GitHub repo**：app 代码 + README。
5. **Demo video**：< 3 分钟，展示 app 运行。
6. **Article**：500+ 词，含概览/意义/问题、aha moment、tip 或社区资源、学到什么/下次怎么做、
   app 运行成本。
7. **Category tag**：Builder Center 项目上打一个分类标签（SoundDoctor 对应 `#workplace-efficiency`）。
8. **Original work**：此前未发布过的 app。

时间线（官方页）：Projects due **January 15**；官方宣传文写明
**January 15, 2027 at 11:59 PM PST**（= 北京时间 2027-01-16 15:59）。
来源：[官方宣传文](https://builder.aws.com/content/3Nf3J1dL47nHYBNjnDDww7EGWuQ/that-app-idea-you-keep-coming-back-to-build-it)

资格提醒（需提交前在 Rules 全文再核一遍）：18+、有 builder.aws.com profile；
部分国家/地区居民被排除。二手汇总的排除名单含香港、澳大利亚、新加坡等，**未见中国大陆**；
但官方 Rules 全文这次抓取只拿到摘要页，完整名单未取到，提交前必须在登录态下打开 Rules tab 全文核对，
不能只凭二手名单。来源（二手，仅作线索）：[aicontest.info 汇总](https://aicontest.info/contest/amplify-your-ideas/)

另有二手参赛者指出 Rules 全文里还有摘要页没有的要求：公开仓需 OSI 批准许可证、视频须口头提及比赛、
视频描述以 `#AWSAmplifyCompetition` 开头。提交前一并在 Rules 全文核对。
来源：[Builder Center 参赛者文章](https://builder.aws.com/content/3O5RQ4t2A1Xs9nn8sFh05k8orQm/aws-has-a-amplify-hackathon-i-cant-enter-so-im-building-along)

## 2. skill 是什么

- 名称：`aws-amplify`，是 AWS Agent Toolkit 里的一个 agent skill（给 AI 编程 agent 的
  指令包：`SKILL.md` + 可选脚本/参考资料），教 agent 用 Amplify CLI 创建、部署、管理 app；
  你描述需求，agent 跑命令。官方举例的 agent 是 Kiro CLI、Claude Code。
  来源：[Deploy with AI coding agents](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-with-ai-agents.html)、
  [Skills - Agent Toolkit for AWS](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/skills.html)
- 它不是 Amplify 服务本身，也不是 MCP server；装上后 agent 在相关任务时自动加载它，
  按它的流程跑 `aws amplifygen3 create / deploy / local backend add` 等命令。
- 安全边界（官方写明）：skill 会要求 agent 在部署 production、删除 app/环境/域名、
  关闭访问控制、断开 Git、删后端等动作前先问你、等你点头；确认类命令在 agent 会话里
  会停住，不加 `--yes` 不执行。来源同上 Deploy with AI coding agents 页。

## 3. 怎么安装、怎么调用（官方路径）

前置（官方）：最新 AWS CLI v2、AWS 账号凭据、Node.js 24+、Amplify 权限。
`aws agent-toolkit` 命令需 AWS CLI ≥ 2.35.0；`aws amplifygen3` 是较新子命令，
装完先用 `aws amplifygen3 help` 验证能看到 `create` / `deploy`，看不到就升级 CLI。

```bash
# 1) 验证 CLI（本机目前没有 aws，需先装最新 AWS CLI v2）
aws --version
aws amplifygen3 help

# 2) 登录（浏览器打开登录；IAM Identity Center 用 aws sso login）
aws login
aws sts get-caller-identity   # 只确认账号对不对；输出含账号 ID/ARN，不要截图外发

# 3) 安装 skill（官方命令；默认装到所有检测到的 agent）
aws agent-toolkit add-skill --skill-name aws-amplify
#    只装给某个 agent 时加 --agent，合法值：
#    claude-code | cline | codex | cursor | devin | gemini-cli | kiro | openclaw | opencode | pi | windsurf | universal
#    例：aws agent-toolkit add-skill --skill-name aws-amplify --agent opencode
#    期望输出形如：Installed aws-amplify (v1) to <Agent>.   ← 这行就是安装证明的核心
```

来源：[add-skill CLI 参考](https://docs.aws.amazon.com/cli/latest/reference/agent-toolkit/add-skill.html)、
[Deploy with AI coding agents](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-with-ai-agents.html)

注意：

- **不要用 `npx skills add aws/agent-toolkit-for-aws --skill aws-amplify` 作为主路径。**
  那条也能装同一 skill，但比赛措辞是 “installed in the AWS Agent Toolkit”，
  官方 `aws agent-toolkit add-skill` 的输出截图/日志证明力最直接；npx 路径只作兜底。
- 装完**重启 agent**，然后在 app 目录里给 agent 下指令（官方示例）：
  `Deploy my app to Amplify and give me the preview URL.`
- SoundDoctor 的调用指令建议写死成一条可复现的 prompt（见 §6 步骤 4），
  让 agent 全程在同一会话里完成 create → preview 部署 → 报 Visit URL，
  这样一份会话日志就能同时证明“装了”和“用了”。

## 4. 证明形式：官方没指定格式，所以做三重证据包

官方页只写 “Proof that the Amplify skill was installed … and used”，
**没有指定截图/日志/文件哪一种**（这次抓取的 Rules 摘要与宣传文均未细化；
提交表单字段需登录后才能确认）。按“评审 AI + 人工都能一眼核到”的标准，
同时准备三层，任一层被要求都能直接交：

| 层 | 内容 | 证明什么 |
|---|---|---|
| ① 安装证据 | 终端截图/日志：`aws agent-toolkit add-skill --skill-name aws-amplify` 命令 + `Installed aws-amplify (vX) to <Agent>.` 输出行，带日期 | skill 确实经 Agent Toolkit 安装 |
| ② 使用证据 | agent 会话记录（导出文本或连续截图）：重启后下 prompt → agent 加载 aws-amplify skill → 跑 `aws amplifygen3 create/deploy` → 输出 `Visit: https://…amplify.app/` | skill 被用来建/部署这个 app，且与 live URL 对得上 |
| ③ 仓内证据 | 公开仓里提交：`amplify.jsonc`（create 生成、官方要求提交进仓）+ `docs/agent-toolkit-proof.md`（写明安装命令、skill 版本、agent 名、prompt 原文、部署命令、preview/production URL、日期，附 ①② 截图） | 评审不点外链也能在仓里核到；README 里链接它 |

补充：

- Article 里设一小节 “Built with the Amplify skill in the AWS Agent Toolkit”，
  复述安装命令与 agent 实际跑的命令；视频里口头提一句并闪过安装输出截图（不占时长）。
- **脱敏**：截图/日志里遮掉 AWS 账号 ID、ARN、任何 key/token；`aws sts get-caller-identity`
  的输出不要进证据包。`amplify.jsonc` 里不放环境变量和 secret（官方明确），
  `.amplify/`、`.secrets/`、`amplify.local.json` 不提交。
- 证据文件命名建议：`docs/proof/01-add-skill.png`、`docs/proof/02-agent-session.md`（或 .png）、
  `docs/proof/03-deploy-visit-url.png`，由 `docs/agent-toolkit-proof.md` 索引。

## 5. 部署路径（静态站，免费档）

### 免费档口径（Gen 3 Basic）

- Basic 计划 **$0/月**：最多 25 个 app、每 app 2 个环境（preview + production）、
  100 GB/月流量、100 万次/月 CDN 请求、5 vCPU-hours + 400 GB-hours 计算（含构建）。
  超量是暂停服务而不是自动扣费（overage 默认关，Basic 无 overage 付费路径）。
  来源：[Pricing and spend limits](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html)
- 不在计划内的单独计费项要避开：外接 S3/Bedrock 等集成、Route 53 自定义域名、
  CloudWatch Logs 超免费量部分。SoundDoctor 纯静态、无后端、无自定义域名，
  正好全部避开；不要为了比赛去连任何集成。
- 账号层面另有一层：现有 AWS 账号是免费计划+抵扣金（悉尼区已有资源）。
  Amplify Basic 本身 $0，但账号免费计划到期后账号状态会影响 app 是否继续在线，
  评审期（1 月中–2 月）内要确认账号不被关停；本计划不绑卡、不升级，
  到期风险在提交前单独核账号状态再决定。

### 路径 A（推荐）：Gen 3 CLI 预构建部署

SoundDoctor 是单文件静态站（`app/index.html`），不需要云端构建：

```bash
cd ~/workspace/jeay/amplify-your-ideas/sounddoctor

# 先查悉尼区已有 app，确认 xiaoyuan-app 到底是 Gen 3 app 还是旧 Hosting app（见 §6 步骤 2）
aws amplifygen3 app list --region ap-southeast-2
aws amplifygen3 app get --app xiaoyuan-app --region ap-southeast-2   # 查不到说明它不是 Gen 3 app

# 若需新建（名字在账号内唯一；用 sounddoctor 还是复用 xiaoyuan-app，执行前定死一个）
aws amplifygen3 create --name sounddoctor --region ap-southeast-2
# create 会在仓根写 amplify.jsonc —— 提交进仓（证据层 ③）

# 先部署 preview 验证（--prebuilt 传目录，CLI 自动打包；index.html 须在该目录根）
aws amplifygen3 deploy --prebuilt app --region ap-southeast-2
# 输出 Visit: https://preview-xxxx--sounddoctor.amplify.app/

# 验证无误、经确认后再上 production（skill 会要求 agent 先问）
aws amplifygen3 deploy --prebuilt app --env production --region ap-southeast-2
# 输出 Visit: https://sounddoctor.amplify.app/  ← 提交用的公开 URL
```

依据：`--prebuilt` 上传本地已构建产物、不跑 install/build，传目录或 zip 均可；
不加 `--env` 默认 preview。来源：
[Deploy without Git](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html)、
[deploy CLI 参考](https://docs.aws.amazon.com/cli/latest/reference/amplifygen3/deployment/create.html)
（注：该 CLI 参考页标题为 deployment create，含 deploy 的 `--prebuilt/--env/--region` 选项说明。）

区域：新版 Amplify 首发 9 个区域含 **Asia Pacific (Sydney)**，悉尼区可用；
但这条来自引用 AWS 发布文的二手文章，执行时以 `app list/create --region ap-southeast-2`
的实际返回为准，报错再换区（换区不影响比赛，只影响延迟）。
来源（二手）：[发布文转述](https://www.agiusalexandre.com/blog/2026-12-05-aws-amplify-for-web-apps-check-the-first-deploy/)

### 路径 B：Gen 3 控制台 zip 上传（CLI 不通时兜底）

Amplify 控制台 → Create app → **Upload code** → 拖入 zip → 填 App name →
Root directory 保持 `./` → Create and Deploy。zip 里放构建产物内容本身
（`index.html` 在 zip 根，不要多套一层文件夹）。更新时重复上传新 zip。
来源：[Deploy without Git](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html)
缺点：这条不经 agent/skill，证明力弱，只作部署兜底，skill 使用证据仍要靠路径 A 的会话。

### 路径 C：旧 Amplify Hosting 手动 zip / Gen 2 ampx（不推荐，仅记录区别）

- 旧 Hosting：控制台 Create new app → Deploy without Git → Drag and drop，
  zip 须是构建产物内容的压缩包（zip 产物内容、不是顶层文件夹），
  手动部署不支持 SSR，zip 上限 5 GB。现有 `amplify.yml` 就是给这条/ Git 构建用的。
  来源：[旧 Hosting 手动部署](https://docs.aws.amazon.com/amplify/hosting/userguide/manual-deploys.html)
- Gen 2 `npx ampx sandbox`（本地开发沙箱）/ `npx ampx pipeline-deploy --branch … --app-id …`
  （CI 里部署后端）只在有 `amplify/backend.ts` 后端定义时才有意义；
  SoundDoctor 现在没有后端，跑它等于新建 AppSync/DynamoDB/Cognito 等按量计费资源，
  与“free tier + 不绑卡”目标冲突，**不要跑**。
- 风险：走旧 Hosting 可能被评审判定为不是 “new AWS Amplify / free tier（Basic）”，
  除非路径 A/B 全挂，否则不用 C 交比赛。

## 6. 可执行步骤（按顺序，含证据采集点）

前置决策（执行前定死）：① app 名用 `sounddoctor` 新建，还是复用悉尼区已有 `xiaoyuan-app`；
② 用哪个 agent 执行（须在 add-skill 的 `--agent` 合法值内，如 opencode / claude-code）；
③ AWS 登录方式（`aws login` 浏览器登录，需本人确认）。

1. **装 CLI**：装最新 AWS CLI v2 + Node.js 24+，`aws amplifygen3 help` 能看到 create/deploy。
2. **查存量**（只读）：`aws login` 后
   `aws amplifygen3 app list --region ap-southeast-2` 与旧线
   `aws amplify list-apps --region ap-southeast-2` 对照，确认 `xiaoyuan-app` 是哪一代、
   占不占 Basic 的 25 app 名额、要不要复用。结果记进 proof 文件（不记账号 ID）。
3. **装 skill 并留证**：跑 `aws agent-toolkit add-skill --skill-name aws-amplify --agent <agent>`，
   全程录终端日志/截图（证据 ①），记下输出的 skill 版本与目标 agent。
4. **重启 agent，下死 prompt**（在 sounddoctor 仓根，同一会话完成部署，证据 ②）：

   > Use the aws-amplify skill. Deploy the static site in ./app to AWS Amplify
   > in region ap-southeast-2 on the free Basic plan: create the app if needed,
   > deploy to preview with --prebuilt, verify the Visit URL loads, and report
   > the exact commands you ran. Do not add a backend, integrations, or a custom
   > domain. Ask me before deploying to production.

5. **验 preview**：打开 Visit URL，确认首屏种子演示可用、麦克风权限在 HTTPS 下能弹；
   截图（证据 ③ 的一部分）。有问题改 `app/index.html` 后重跑 deploy（同一会话续跑，
   保持日志连续）。
6. **上 production**：本人确认后 agent 跑
   `aws amplifygen3 deploy --prebuilt app --env production --region ap-southeast-2`，
   记录 production Visit URL 并截图；无痕窗口验证任何人可达。
7. **落仓**：提交 `amplify.jsonc`、`.gitignore`（确保 `.amplify/` 在内）、
   `docs/agent-toolkit-proof.md` + `docs/proof/` 截图/会话导出（脱敏后）；
   README 改 Gen 3 口径并链接 proof 文件；补 OSI 许可证文件（若 Rules 全文确认要求）。
8. **提交材料对齐**：Article 加 skill 小节 + 运行成本（Basic $0 及额度）；
   视频 <3 分钟、口头提比赛与 skill、描述按 Rules 全文要求处理；
   Builder Center 项目打 `#workplace-efficiency`，填 live URL / repo / 视频 / 文章，
   证明字段按表单实际要求交 ①②③ 中对应层。
9. **评审期保活**：提交后到 2 月底不删 app、不改 production 内容大结构；
   定期打开 live URL 自查（Basic 超量会暂停，静态站正常流量远低于 100 GB）。

## 7. 未判定 / 待核（不许当已确认）

- 证明的**提交字段形式**（上传图片？填链接？写在文章里？）未确认——需登录 Builder Center
  打开提交表单看字段；三重证据包就是为覆盖所有可能。
- Rules **全文**未取到：排除国家完整名单、许可证/视频 hashtag 等附加要求、
  截止时间以 1 月 15 日还是规则文本的其它日期为准，均以登录态 Rules tab 全文为准；
  安全做法是按 2027-01-15 11:59 PM PST 前提交。
- `xiaoyuan-app` 的实际类型（Gen 3 / 旧 Hosting）、所在账号计划状态、Basic 名额占用，
  未登录核实（本机无 AWS CLI）；步骤 2 就是干这个的。
- 悉尼区 Gen 3 可用性来自二手转述，执行时以 CLI 实际返回为准。
- 本计划未部署、未绑卡、未创建任何 AWS 资源；所有命令待批准后执行，
  production 部署与任何付费/绑卡动作另行确认。

## 来源汇总

- 比赛页：https://builder.aws.com/build/hackathons/f6996585-e410-3e91-911c-cffaf779e7ae/amplify-your-ideas?tab=rules
- 官方宣传文：https://builder.aws.com/content/3Nf3J1dL47nHYBNjnDDww7EGWuQ/that-app-idea-you-keep-coming-back-to-build-it
- Gen 3 入门：https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html
- Agent 部署/装 skill：https://docs.aws.amazon.com/amplify/latest/userguide/deploy-with-ai-agents.html
- add-skill CLI 参考：https://docs.aws.amazon.com/cli/latest/reference/agent-toolkit/add-skill.html
- Agent Toolkit skills 说明：https://docs.aws.amazon.com/agent-toolkit/latest/userguide/skills.html
- 无 Git 部署（zip / --prebuilt）：https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html
- 价格/Basic 免费档：https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html
- 旧 Hosting 手动部署：https://docs.aws.amazon.com/amplify/hosting/userguide/manual-deploys.html
- 二手（资格名单/区域，仅线索）：https://aicontest.info/contest/amplify-your-ideas/ 、
  https://builder.aws.com/content/3O5RQ4t2A1Xs9nn8sFh05k8orQm/aws-has-a-amplify-hackathon-i-cant-enter-so-im-building-along
