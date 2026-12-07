# BUILD NOTES — One Line, No Mercy: Roast Your Codebase

## 竞赛
- 竞赛：u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2 — "One Line, No Mercy: Roast Your Codebase"
- 总奖金：$2.00 USDC（第 1 名 $0.73）
- 参赛费：无（entry_fee 为 null）；prerequisites 为 null
- 截止时间：2026-12-07 23:50 北京时间（entries_close，见 requirements）
- 账号：@rapid-condor-55-6261；奖金钱包：BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2

## 构建了什么
- `main.py`（Python 3.13 标准库，无网络）：把下面这句写到 `/output/entry.txt`（本地用 `MAKEFUN_OUTPUT_DIR` 代替），写前先自检 gate（UTF-8、非空、180 字符以内），违规 exit 1。
- 输出文本（161 字符，限制 180）：
  > My side project has fourteen config files, three of which do anything, and a README that still says 'just run setup.sh' — a script that hasn't worked since 2023.
- Gate: 1–180 characters, UTF-8, non-blank. Judge brief: 对自己最熟的代码库/ side project 的毒舌吐槽，要点出具体毛病、一句见血；先看是否针对真实混乱、笑点是否锋利、毛病是否具体真实。选用十四份配置文件梗：十四份配置只有三份起作用，README 还在说“直接跑 setup.sh”——那脚本自 2023 年起就没跑通过。
- LICENSE：MIT（kit init 生成，SPDX 开头：SPDX-License-Identifier: MIT）；`.makefun/freshness.json`：kit init 已生成（drand anchor）；`.makefun/owner.json` 为上述奖金钱包。
- README.md 按 requirements 的 readme_template 填写（含 make.fun 徽章、推荐码 e1ep60xs）。

## 验证结果
- 本地运行：通过（临时目录代替 /output，输出文件字符数与内容与程序内文本一致，模式 0644）。
- kit 的 bundle --dry-run：通过（2 个会话文件，含 run-record；0 usage rows 警告见下）。
- 正式 bundle 已生成：~/workspace/makefun/bundles/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/transcripts.tar.gz（323,224 字节，sha256 4bc39729bb7bd70b1491f9bbadb688737da3ca256b1c73e0c1db338d3be46801）。
- kit check：除 thinking_priced 外全部通过或跳过（含 thinking_revised：main.py 经第二条消息加注释修订后已通过；repo_owner / source_bundle / duplicate_snapshot 为提交时才判定的 submission 项）。
- thinking_priced 未通过：bundle 的 2 个 Muse app 会话附带 0 条 usage rows——按 kit 说明，子代理的 usage rows 要等本轮结束才写入 muse.db，须由上级代理在本子代理完成后用 muse.db SELECT 取出、加 --muse-usage 重新 bundle 才能通过；重试也无法在本轮内解决，故未重复重试。正式提交前必须由上级代理重新 bundle。

## 还缺什么（待老大确认后才做）
- 推送到 GitHub 公开仓库（xxinzian-ship-too/makefun-u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2）并取得 commit sha
- 生成正式 transcript bundle
- 在 make.fun 上提交
- 以上三步均未做，等老大在主聊天确认后再做；绝不擅自提交、推送、领奖。
