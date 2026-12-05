# ChatLedger — Paste chat, get ledger

> Paste the day's chat messages. Get a clean, colour-coded Excel ledger.
> Nothing leaves your device.

Built for **Arbiter Hacks V1** (General Track), December 2026.

## The problem

Every evening, sales agents in Chinese group chats (WeCom) receive the day's
orders as plain chat messages — a mix of tally lines like `张三 5 单` and one
multi-line block per order (recipient / phone / address / device / operator /
channel). Someone has to copy all of it by hand into a monthly merchant
ledger spreadsheet. It takes ~30 minutes a night, and one mistyped phone
number breaks the ledger.

ChatLedger turns the paste into the finished ledger in seconds.

## How it works

1. **Paste** the day's messages into the box (or click *Load sample*).
2. **Parse** — the parser recognises:
   - **Count lines** — `姓名 + 单数`, e.g. `张三 5 单`, `李四 三单`,
     `王五 十二单` (Arabic digits and Chinese numerals up to 99; a repost
     of the same name is a correction — last post wins).
   - **Per-order blocks** — starting at `收件人：`, taking the phone number
     only from the 11 digits after `手机号码：` (house numbers in the
     address are never mistaken for phones) and the device from `机具：`.
     A repost of the same order is deduped by phone number (first wins).
   - Anything that matches neither is kept in an **unrecognized lines**
     list — nothing is ever silently dropped.
3. **Review & edit** — per-person counts are editable in place; click a
   status cell to cycle 正常 → 未激活 → 退, and the whole row recolours
   exactly like the paper ledger (green / red / orange). The daily
   summary （总寄件 / 总激活 / 退件 / 未激活 / 总和） updates live.
   遗留激 / 码牌 / 金额 can be filled in by hand.
4. **Export** — one click downloads a two-sheet `.xlsx`:
   - **商户台账 / Ledger** — the merchant ledger with the same whole-row
     colours (green `FF92D050` = active, red `FFFF0000` = inactive,
     orange `FFFFC000` = returned).
   - **每日汇总 / Daily summary** — per-person counts plus the summary
     figures. A CSV export of the ledger is available too.

The UI is bilingual (中文 / English toggle) so the demo is easy to follow
in either language.

## Privacy

**100% local.** No backend, no account, no network calls at all once the
page is loaded. Everything you paste is processed in your browser and
never leaves your device.

## How to run

No build step, no dependencies. Just open `index.html` in any browser,
or serve it with any static server:

```sh
python3 -m http.server 8080
# open http://localhost:8080/
```

## How it was built

A single static page (`index.html`, zero dependencies). The `.xlsx` export
is written by a hand-rolled minimal writer — stored (uncompressed) ZIP
entries + CRC32, with a `styles.xml` carrying the exact ledger fills.
(SheetJS Community Edition cannot write cell styles, so it was not used.)

Verified headless before submission: 30/30 browser checks (parse results,
status cycling, editable counts, bilingual toggle, exports) and 12/12
`.xlsx` checks with openpyxl (sheet names, headers, values, whole-row
fills) — zero console errors, zero external requests.

## What's next

- CSV import (paste a spreadsheet back in).
- Monthly roll-up across days.
- Support for more chat message formats.

## Demo

Video (2–3 min): see `demo/` for the voiceover script and storyboard.
The video is hosted on YouTube: *(link added at submission time)*.

## License

MIT — see `LICENSE`.

---

# ChatLedger · 开单汇总助手

> 粘贴当天的群聊消息，一秒得到颜色分明的 Excel 台账。
> 什么都不会离开你的设备。

为 **Arbiter Hacks V1**（General 赛道）制作，2026 年 12 月。

## 解决的问题

每天傍晚，销售员会在企业微信群里收到当天的订单消息——有的是
`张三 5 单` 这样的报数行，有的是每单一个多行消息块（收件人 / 电话 /
地址 / 机具 / 话务员 / 渠道）。有人要把这些手工抄进月度商户台账，
每晚约 30 分钟，一个电话号码抄错整张表就乱了。

ChatLedger 把粘贴变成成品台账，只需几秒。

## 使用方法

1. **粘贴**当天消息（或点「加载示例」）。
2. **解析**——解析器会识别：
   - **报数行**——`姓名 + 单数`，如 `张三 5 单`、`李四 三单`、
     `王五 十二单`（阿拉伯数字和中文数字，最大 99；同一人重复报数
     以最后一次为准，即视为更正）。
   - **每单消息块**——从 `收件人：` 开始，电话只取 `手机号码：` 后的
     11 位数字（地址里的门牌号绝不会被误认成电话），机具取 `机具：`
     后的值。同一电话重复出现只保留第一次。
   - 两者都不匹配的行会进**未识别行**列表——绝不悄悄丢掉任何内容。
3. **检查与修改**——每人单数可直接改；点状态格可循环切换
   正常 → 未激活 → 退，整行颜色随之变化，和纸质台账完全一样
   （绿 / 红 / 橙）。每日汇总（总寄件 / 总激活 / 退件 / 未激活 /
   总和）实时更新；遗留激 / 码牌 / 金额可手工填写。
4. **导出**——一键下载两张表的 `.xlsx`：
   - **商户台账**——带整行颜色的商户表（绿 `FF92D050` = 正常，
     红 `FFFF0000` = 未激活，橙 `FFFFC000` = 退）。
   - **每日汇总**——每人单数 + 汇总数字。另可导出台账 CSV。

界面中英文一键切换。

## 隐私

**100% 本地。**没有后端、没有账号，页面加载后没有任何网络请求。
你粘贴的一切都在浏览器里处理，绝不离开你的设备。

## 运行方法

无需构建、无依赖。用任何浏览器直接打开 `index.html` 即可，
或用任意静态服务器：

```sh
python3 -m http.server 8080
# 打开 http://localhost:8080/
```

## 实现方式

单个静态页面（`index.html`，零依赖）。.xlsx 导出由手写的最小写入器
生成——stored（不压缩）ZIP + CRC32，`styles.xml` 里写着台账的精确
颜色。（SheetJS 社区版写不出单元格样式，所以没有用它。）

提交前已做无头验证：浏览器检查 30/30（解析结果、状态切换、可编辑
单数、中英文切换、导出）与 openpyxl 的 .xlsx 检查 12/12（表名、表头、
数值、整行颜色）——0 控制台错误，0 外部请求。

## 下一步

- CSV 导入（把表格再粘贴回来）。
- 按月汇总多天数据。
- 支持更多聊天消息格式。

## 演示

演示视频（2–3 分钟）：旁白脚本与分镜见 `demo/`。
视频托管在 YouTube：（提交时附上链接）。

## 许可证

MIT，见 `LICENSE`。
