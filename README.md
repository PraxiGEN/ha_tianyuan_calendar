# <img src="custom_components/tianyuan_calendar/brand/icon.png" width="64"> 天元历法 (TianYuan Calendar)

[![Release](https://img.shields.io/github/v/release/PraxiGEN/ha_tianyuan_calendar)](https://github.com/PraxiGEN/ha_tianyuan_calendar/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/PraxiGEN/ha_tianyuan_calendar/blob/main/LICENSE)
[![Marketplace](https://img.shields.io/badge/Marketplace-Available-blue.svg)](https://www.hacs.xyz/docs/marketplace/)
[![Home Assistant 2026.1.0 or newer](https://img.shields.io/badge/Home%20Assistant-2026.1.0%2B-41bdf5.svg)](https://www.home-assistant.io/)

**天元历法（TianYuan Calendar）** 是深度融合中国传统天文、术数与中医时间医学的 Home Assistant 历法引擎：以真太阳时校准为基准，在本地离线完成农历、节气、八字排盘、周易卦象与子午流注推算。

## ✨ 核心特性

- 📅 **基础历法**：农历日期、闰月提醒、月相，二十四节气倒计时与精确交节时刻（含物候），法定节假日与调休安排（内置数据），十二时辰宜忌；含天元历法、生日提醒两个日历实体（生日支持公历/农历混合输入）。
- ☀️ **真太阳时双模式**：按地理经度修正经度偏移与均时差；计算基准模式支持 `系统时间 (ST)` 与 `真太阳时 (TST)` 切换，默认 ST，兼容日常查看与专业排盘两种场景。
- ☯️ **八字与术数**：四柱八字（五行、纳音、十神、长生十二神、胎元、命宫、身宫）、冲煞、十二天神、东方星宿；小六壬、梅花易数、皇极经世（值年卦 / 动态值月卦）、易经 64 卦详注查阅（实时随动 / 手动检索）。
- 🌿 **中医时间医学**：子午流注（纳甲法、纳子法、灵龟八法、飞腾八法、迎随补泻）与五运六气（六步气机、年度总览），按真太阳时实时提醒经络循行与开穴。
- 📚 **专业功能按需开启**：选项内「专业功能」开关（需同时开启天元岐黄与天元术数）开放辅行诀脏腑用药法、伤寒杂病论级联辨证与六爻筮法；不对任何用户设令牌或隐藏口令。
- 🏠 **本地离线计算**：基于 lunar-python，内置易经详注、辅行诀、伤寒条文与五运六气本地数据库，不访问外部网络。
- ⚙️ **按需生成与动态清理**：主设备「天元农历」常驻，天元岐黄 / 天元术数子设备由开关按需创建；关闭任一开关自动清理对应实体与注册表记录，不留“幽灵实体”。
- 🔄 **可调刷新与内置卡片**：刷新频率 1–1440 分钟（默认 1 分钟）；内置 Lunar Card 前端资源开关默认关闭，开启后自动注册卡片资源并随版本刷新缓存。

## 📦 安装

需要 **Home Assistant 2026.1.0** 或更高版本；为确保集成品牌图标正确显示，建议使用 **Home Assistant 2026.3+**。

### 通过市场安装（推荐）

> 自 Home Assistant **2026.11** 起，HACS 已内置为系统自带的 **市场（Marketplace）**，位于 **设置 > 市场**；更早版本请先独立安装 [HACS](https://www.hacs.xyz/)。

[![在 Home Assistant 市场中打开天元历法。](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=PraxiGEN&repository=ha_tianyuan_calendar&category=integration)

或者手动操作：

1. 打开 Home Assistant，进入 **设置 > 市场**。
2. 搜索 **“天元历法”**（或 `TianYuan`）。
3. 进入详情页,点击 **安装**。
4. 前往设置 > 设备与服务 > 添加集成，搜索 **天元历法** 并完成配置向导。。

> 安装或更新后仅在 Home Assistant 提示时重启。

## 🔗 更多

- **文档：** [配置与使用指南](md/DOCS.md) | [更新历史](md/CHANGELOG.md)
- **感谢：** [lunar-python](https://github.com/6tail/lunar-python) 提供的核心历法算法库（作者 [6tail](https://github.com/6tail)）。
- **贡献：** 欢迎提交 Issues 或 Pull Requests，参与前请阅读 [CONTRIBUTING.md](https://github.com/PraxiGEN/.github/blob/main/CONTRIBUTING.md)。
- **AI 协作：** 在 AI 编码助手协助下完成开发。
- **免责声明：** 本集成提供的数据仅供传统文化研究与居家参考使用；涉及中医养生、用药及择日等信息时，请结合专业医师与专业人士建议。
- **许可：** [MIT](LICENSE)。

## ⭐ 支持

如果它帮到了您，欢迎点个 Star，也欢迎分享给需要的朋友。
