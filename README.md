# 🕒 考勤工时记录 · Attendance Local

> 纯本地 · 单文件 · 免安装 · 数据不出浏览器

**一个双击就能用的本地考勤工时工具。** 录入上下班打卡，自动算出正常工时和加班时长，支持白班/夜班、休息段扣除、周末节假日识别。数据全部存在你自己的浏览器里，**不上传任何服务器，无需注册、无需联网**。

![version](https://img.shields.io/badge/version-1.2.2-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![platform](https://img.shields.io/badge/platform-浏览器-lightgrey)
![size](https://img.shields.io/badge/size-单文件%20~64KB-orange)

---

## 📸 效果预览
<img width="1437" height="578" alt="image" src="https://github.com/user-attachments/assets/5ce2ab4b-0f1e-42bb-9553-e8eaf81319b9" />
录入：
<img  alt="image" src="https://github.com/wuleitianxinjue/attendance_tracker/blob/main/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-12-27%20075808.png" />
日历：
<img  alt="image" src="https://github.com/wuleitianxinjue/attendance_tracker/blob/main/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-12-27%20075818.png" />
查询：
<img  alt="image" src="https://github.com/wuleitianxinjue/attendance_tracker/blob/main/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-12-27%20075824.png" />
设置：

> 💡 建议在这里放 1~2 张截图：把「录入页」和「设置页」各截一张，放进仓库（比如 `screenshots/` 目录），然后把下面链接换掉，星标转化率会明显提升。

```html
<!-- 示例：
<img width="1247" height="366" alt="image" src="https://github.com/user-attachments/assets/93f24cf6-0a6e-4c15-bea8-a13827519121" />

![录入页](screenshots/main.png)
![设置页](screenshots/settings.png)
-->

```

---

## ✨ 为什么用它

很多免费的在线考勤工具要注册、要联网，数据还在别人服务器上。这个工具不一样：

- **真正零门槛**：单个 HTML 文件，双击用浏览器打开就能用，不用装环境、不用联网
- **数据完全归你**：所有记录只存在本地浏览器（localStorage），不上传、不追踪
- **算得准**：白班夜班跨天、休息段扣除、加班分类型，规则都能按自己排班调

## 🔧 功能特性

- **工时自动计算**：按班制自动区分 **平时加班 / 周末加班 / 节假日加班**
- **作息完全可配置**：上下班时间、加班起算、两段休息，设置页下拉框随心调
- **休息段开关**：每段休息可单独勾选，勾选才扣工时（适配 无休息 / 单段 / 双段）
- **白班 / 夜班**：夜班跨天（次日下班）正确计算
- **周末 / 节假日**：周末全天按加班；节假日可在设置里自行维护
- **实时预览**：录入时即时看到计算结果，错了马上改
- **备份 / 恢复**：一键导出全部数据为 JSON，换设备可导入
- **零依赖**：纯前端单文件，无需联网、无需安装

## 🚀 快速开始

1. 下载 `index.html`，双击用浏览器打开（推荐 Chrome / Edge）
2. 首次使用，先进入 **设置 → 作息与班次**，确认作息是否符合你的排班
3. 回到录入页，选日期、班次，填上下班打卡时间，保存即可
4. 换设备或备份时，用「导出 / 导入」功能

> 💡 也可以直接点 GitHub 上的 `index.html` 查看源码，但**建议下载到本地再用**，功能才完整。

## ⚙️ 默认作息

| 班次 | 上班 | 下班 | 加班起算 | 休息段1 | 休息段2 |
|---|---|---|---|---|---|
| 🌞 白班 | 08:30 | 17:30 | 18:00 | 12:00–13:00 | 17:30–18:00 |
| 🌙 夜班 | 20:30 | 次日05:30 | 次日06:00 | 次日00:00–01:00 | 次日05:30–06:00 |

> 正常班各扣掉 1 小时班中休息 = 8 小时。**没有休息的，在设置里取消勾选对应休息段即可**，不扣时。

## 💾 数据存储说明

| 内容 | 键名（localStorage） |
|---|---|
| 考勤记录 | `my_attendance_records` |
| 作息配置 | `my_attendance_shiftcfg_v1`（含 `_ver`，版本升级自动重置为默认） |
| 节假日 | `my_attendance_holidays` |

> ⚠️ 清除浏览器缓存 / 站点数据会清空记录，重要数据请定期用「导出」备份。

## 🗺️ 路线图

- [ ] 月度统计与工时汇总导出（CSV / Excel）
- [ ] 加班时长可视化图表
- [ ] 支持更多班制（如两班倒、做一休一）
- [ ] 深色模式

有想要的功能？欢迎提 Issue 或 PR 👋

## 📝 更新日志

### v1.2.2
- 修复设置页下拉框不自动回显当前作息：小时判断漏了补零（`8` ≠ `08`），导致个位数小时匹配失败、回落成 `00`
- 分钟判断统一补零，消除同类隐患
- 新增防回归自检，保证 14 个时间下拉框都能正确选中

### v1.2.1
- 设置页 DOM id 由中文改为英文，避免中文 id 取不到元素读到 `NaN`
- 保存作息时自动补回跨天偏移（夜班次日时间不再被存成当天）
- 配置加版本号，升级时自动丢弃不兼容的旧配置

### v1.2.0
- 休息段支持独立开关（勾选才扣工时）

## 🤝 贡献

欢迎任何形式的贡献：提 Bug、建议功能、改文档、发 PR 都行。发现问题是帮大忙，直接开 Issue 即可。

## 📄 License

[MIT](./LICENSE) © 本项目作者
