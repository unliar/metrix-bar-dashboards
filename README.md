# Metrix.Bar 实用看板

三个可通过 Metrix.Bar 看板源安装的菜单栏看板。

| 看板 | 功能 |
| --- | --- |
| 日历 | 中文月历，支持翻月、选择日期和回到今天。 |
| 本机端口 | 在 macOS 上按进程查看 TCP 监听和 UDP 绑定，支持搜索及按监听范围筛选。 |
| 行情看板 | 查看美股、港股和 A 股的自选报价、分时和日 K。行情全部来自自建行情网关。 |

## 看板截图

截图使用示例数据。

### 日历

<img src="screenshots/calendar-preview.png" alt="日历看板的中文月历" width="324">

### 本机端口

<img src="screenshots/local-ports-preview.png" alt="本机端口看板按进程展开监听详情" width="515">

### 行情看板

<img src="screenshots/stock-board-preview.png" alt="行情看板的分时走势和日 K 详情" width="365">

## 安装

在 Metrix.Bar 的「看板源」添加以下地址，刷新目录后安装所需看板。

```text
https://raw.githubusercontent.com/JasonChou0v0/metrix-bar-dashboards/main/index.json
```

## 桌面小组件

使用 Metrix.Bar 0.2.0 或更新版本。在 macOS 14 或更新版本中，右键点击桌面，选择「编辑小组件」，找到 Metrix.Bar 并选择要显示的看板。三个看板均提供小、中两种尺寸。

- **日历**显示今天的日期，或高亮今天的当前月月历。
- **本机端口**显示 TCP 监听数量和最近采集时间，需要运行下方的采集脚本。
- **行情看板**显示首选标的，或最多三只自选标的的报价及最近收取时间。

点击小组件会打开完整看板。只使用桌面小组件时，应用自动轮询最短间隔为一分钟，卡片重绘由系统调度。

## 启动本机端口采集

在 macOS 上下载或克隆本仓库，从仓库目录运行采集脚本，并保持终端窗口打开。

```sh
sh support/local-ports/collect-local-ports.sh --watch
```

脚本每 15 秒读取一次系统套接字清单，将快照写入 `~/.local/state/metrix-bar/local-ports/snapshot.tsv`。快照仅供当前用户的看板读取。按 `Ctrl+C` 可停止采集。监听范围由绑定地址判断，局域网可达性以另一台设备的实测结果为准。

## 配置行情看板

在看板输入参数中编辑「标的列表」，用逗号分隔。示例为 `US.AAPL,HK.00005,SH.601398`。点击列表中的标的即可查看图表。

日 K 图默认只显示最近半年，并叠加 MA5 / MA10 / MA30 / MA47 和布林带（20 日、±2σ，中轨就是 MA20；上下轨用细线、中轨用亮色实线）。原生 `candlestick` 只接受 `candles`，不支持在同一张图里叠 `series`，所以这块图是用 `Canvas` 自绘的（蜡烛、均线、网格、刻度都由脚本画），代价是没有原生图表的悬停气泡。

列表面板的高度会随标的数量自动增长（约 11 行以内不滚动），每行右侧有一条当日迷你分时折线，按当日涨跌着色；分钟线缓存 60 秒，且不会阻塞报价先显示。

列表每行的副标题会显示最近三个交易日的最低价 `3日低 x.xx`；当日最低跌破前两日最低时标「▼新低」（用跌色），对应「三日不新低」的判断。日 K 数据缓存 10 分钟，不会跟着 15 秒报价刷新反复请求。

两个阈值互相独立，都可以填 0 关闭：

| 输入项 | 默认 | 作用 |
| --- | --- | --- |
| 提醒阈值 | 3% | 涨跌幅绝对值达到该值时标 `‼` |
| 三日新低预警 | 1% | 现价距三日低 ≤ 该值时发 macOS 系统通知，并在行内标 `⚠` |

同一个标的每天只提醒一次，价格回到预警值 +0.5% 以上后重新武装，避免在边界反复横跳刷屏。首次使用需要在系统里允许 Metrix.Bar 的通知权限。

### 行情网关

美股、港股和 A 股行情全部来自自建 [market-data-gateway](../market-data-gateway)，默认地址 `https://mdg.flyneko.com`，可在「行情网关」输入框里改成别的实例。看板不再直连东方财富，`permissions` 里只声明网关域名。

- 网关按标的逐个请求，因为它的 HTTP API 没有批量报价接口；N 个自选就是 N 个并发请求。
- 网关按标的一致性哈希选 provider，个别标的可能长期落在取不到数的源上（实测 sina 对部分科创板个股返回 `last=0`）。取不到报价时按 `tencent → gelonghui → sina` 重试，并记住可用的那个，稳态仍只发一个请求。
- 指数必须钉死数据源：同一个指数代码在不同 provider 上可能指向别的品种（`DJIA.US` 在 gelonghui 是一只道指备兑 ETF），所以指数只用校验过的那一个 provider，失败就显示缺数据，不换源串数据。
- 美股指数（`IDX.DJIA` / `NDX` / `SPX` / `IXIC`）目前只有报价：网关的 kline / minute-line 对这些代码返回 502，分时和日 K 会显示「暂不可用」。
- 把网关换成别的域名时，`dashboards/stock-board.bar` 里的 `<network origin>` 也要一起改，否则请求会被看板沙箱拦截。
- 「网关数据源(可选)」可填 `sina` / `tencent` / `gelonghui` 强制指定 provider，留空由网关自动路由。

`index.json` 位于仓库根目录，`.bar` 文件放在 `dashboards/`，截图放在 `screenshots/`。按看板 ID 将辅助脚本和配置模板放入 `support/<看板 ID>/`。修改 `.bar` 后需更新其版本及索引中的 SHA-256 摘要。[Metrix.Bar 看板源文档](https://metrix.bar/zh/docs/registries)
