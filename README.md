# Note Calendar - Obsidian 日历插件

**中文** | [English](README-en.md)

[![GitHub release](https://img.shields.io/github/v/release/Is-Ming/obsidian-note-calendar)](https://github.com/Is-Ming/obsidian-note-calendar/releases)
[![Downloads](https://img.shields.io/github/downloads/Is-Ming/obsidian-note-calendar/total)](https://github.com/Is-Ming/obsidian-note-calendar/releases)
[![License](https://img.shields.io/github/license/Is-Ming/obsidian-note-calendar)](LICENSE)

本插件已经上架 [Obsidian 社区插件市场](https://github.com/obsidianmd/obsidian-releases)，欢迎使用和反馈。

一个轻量的 Obsidian 日历插件：在月视图中展示公历、农历、节气、法定假日与调休，自动将笔记的创建/修改日期关联到日历，并支持一键创建日记、周记、月记、季记和年记。

![日历视图](assets/calendar.png)

## 功能特性

1. **日历视图**：月视图，显示周数、公历、农历、节日、节气、调休班休标记，支持亮色/暗色主题。
2. **笔记关联**：自动扫描仓库笔记，按创建/修改日期标记到日历上（绿色 = 新增，蓝色 = 更新）。
3. **笔记创建**：支持日记、周记、月度、季度、年度五类笔记，标题格式与保存路径各自独立配置，弹窗中支持路径筛选和树状文件夹选择。
4. **季度显示**：日历标题可显示当前季度，支持数字（1季度）、季节（春季）或自定义命名，首季起始月可调。
5. **外观自定义**：主题色支持跟随 Obsidian 强调色或手动设置，周末颜色、字体、字号均可调整，支持一键恢复默认。
6. **模板支持（可选）**：集成 Templater，创建五类笔记时自动套用模板；未安装 Templater 不影响任何现有功能。

## 安装指南

### 方式一：手动安装

1. **下载插件**：从 [Releases](https://github.com/Is-Ming/obsidian-note-calendar/releases) 下载最新版本的 `note-calendar.zip`。
2. **放入插件目录**：解压 `note-calendar.zip`，将得到的 `note-calendar` 文件夹放入仓库的 `.obsidian/plugins/` 目录下，最终结构为：

   ```
   .obsidian/plugins/note-calendar/
   ├── main.js
   ├── manifest.json
   └── styles.css
   ```

   也可以直接下载 Release 中的 `main.js`、`manifest.json`、`styles.css` 三个文件放入该目录。
3. **启用插件**：在 Obsidian 设置中打开插件列表，找到并启用 "Note Calendar"。

### 方式二：Obsidian 社区插件市场安装

1. **打开社区插件市场**：在 Obsidian 设置中找到社区插件市场。
2. **搜索插件**：搜索 "Note Calendar"。
3. **安装并启用**：点击"安装"，安装完成后点击"启用"。

## 快速上手

- 启用插件后，日历会自动在右侧边栏打开；也可以通过命令面板执行「切换日历视图」显示/隐藏日历。
- 点击 `‹‹` `‹` `›` `››` 切换月/年，点击「今」回到今天，点击任意日期查看当天笔记列表。
- 笔记列表顶部的 `+`、`周`、`月`、`季`、`年` 按钮分别用于创建日记、周记、月度、季度、年度笔记；弹窗中可修改标题和保存路径。
- 点击笔记名称可直接打开对应文件；新建、修改、重命名、删除笔记时日历会自动刷新。
- 命令面板中的「重新扫描笔记」可在需要时手动重建笔记缓存（正常情况下缓存由文件事件自动维护）。

![创建笔记对话框](assets/create-dialog.png)

## 插件设置说明

设置页按分组展示，支持点击分组标题收起/展开，底部有「恢复默认设置」按钮（会重置全部配置）。

![设置面板](assets/settings-overview.png)

### 外观

- **主题模式**：跟随 Obsidian / 深色 / 浅色
- **一周起始日**：周日或周一
- **周末颜色**：周六、周日显示的颜色，点击 ⟳ 按钮还原默认
- **跟随 Obsidian 强调色**：开启后主题色实时跟随 Obsidian 的强调色（设置 → 外观 → 强调色），并隐藏下方的主题颜色配置项
- **主题颜色**：今天、选中状态和节假日的显示颜色，点击 ⟳ 按钮还原默认
- **字体**：默认、微软雅黑、宋体、黑体、Arial、Helvetica、Verdana、Tahoma、Segoe UI，共 9 种
- **字号**：10–20px

### 显示

- **显示公历假日 / 显示调休 / 显示农历日期 / 显示农历假日 / 显示节气 / 显示季度**：各自独立开关

### 季度显示设置

- **季度显示模式**：数字（1季度）/ 春夏秋冬（春季）/ 自定义命名
- **首季起始月份**：季节或自定义模式下设置第一个季度从哪个月开始
- **自定义季度名称**：用逗号分隔恰好 4 个名称，不足会自动补齐并提示

### 五类笔记设置（日记 / 周记 / 月度 / 季度 / 年度）

- **标题格式**：每类独立配置，支持变量：
  - 日记：`YYYY`、`MM`、`DD`
  - 周记：`YYYY`、`{week}`
  - 月度：`YYYY`、`MM`
  - 季度：`YYYY`、`{quarter}`
  - 年度：`YYYY`
- **默认文件夹路径**：每类独立配置，输入框支持筛选，点击 📁 按钮可弹出文件夹选择窗口自动填充
- **模板文件**：每类独立配置（需 Templater，见下方"模板支持"），点击按钮可选择文件；路径无效时输入框显示红色边框

### 笔记扫描

- **扫描目录**：限定只扫描某个目录下的笔记（留空 = 整个仓库），与创建笔记的默认保存路径无关，支持 📁 按钮选择
- **手动扫描**：点击「扫描」按钮立即重新扫描所有笔记

## 模板支持（Templater，可选）

本插件可选集成 Templater 插件：创建日记/周记/月记/季记/年记时自动套用模板。**不安装 Templater 不影响本插件任何现有功能。**

**前提**：安装并启用社区插件 [Templater](https://github.com/SilentVoid13/Templater)。

**配置步骤**：

1. 用 Templater 语法写一个模板文件（普通 `.md` 文件即可，不要求放在 Templater 的模板目录内），例如 `templates/日记模板.md`：

   ```markdown
   ---
   created: <% tp.date.now("YYYY-MM-DD HH:mm") %>
   type: daily
   ---

   # <% tp.file.title %>
   ```

2. 打开本插件设置 → 日记设置 → **模板文件**，填入该文件路径（或点击旁边的按钮在文件选择窗口中选择）
3. 在笔记列表点击对应类型按钮创建笔记（`+` 为日记，其余为周/月/季/年），内容即为模板渲染结果

![Templater 模板文件设置](assets/templater-setting.png)

**行为说明**：

- 模板路径留空 = 创建空笔记（默认行为，与未安装 Templater 时一致）
- `<% tp.file.title %>` 会替换为弹窗中最终确定的标题
- 模板文件不存在或渲染失败：保留空笔记并弹出提示，不会中断创建流程
- 若你在 Templater 中开启了"文件夹模板"（Folder Templates）并指向笔记的保存目录，本插件会自动跳过自己的模板套用，避免内容重复（建议只在一处配置）

## 常见问题

**Q：为什么某一年没有"休 / 班"标记，周末颜色也不跟随调休变化？**
法定假日与调休数据来自内置的 `lunar-javascript`，不会联网自动更新，每年随插件版本更新。如果日历中某年没有假日标记，说明当前插件版本的数据尚未覆盖该年份，升级到新版本插件即可。

![2027 年春节假期与调休标记](assets/calendar-2027.png)

**Q：周末颜色为什么会变化？**
周末颜色跟随调休状态：调休上班的周末显示为普通工作日颜色，放假的工作日显示为周末颜色。

**Q：启用后日历没有出现 / 想临时隐藏日历？**
启用插件时日历会自动在右侧边栏打开。之后可通过命令面板执行「切换日历视图」显示或隐藏。

**Q：笔记没有显示在日历上？**
检查 设置 → 笔记扫描 → 扫描目录 是否限制了范围（留空为全库），然后点击「扫描」或执行命令「重新扫描笔记」。

**Q：同时用了 Templater 的 Folder Templates，内容重复了？**
只需在一处配置模板：要么在 Templater 中配置文件夹模板，要么在本插件的笔记设置中配置模板文件。本插件检测到 Folder Templates 指向保存目录时会自动跳过自身模板。

## 兼容性

- 最低 Obsidian 版本：1.5.8
- 仅支持桌面端（`isDesktopOnly: true`）

## 更新日志

### v1.4.3 — 2027 年法定假日数据与文档完善（2026-12-23）

- 升级 `lunar-javascript` 至 1.7.9，新增 2027 年法定假日与调休数据
- 移除仓库中多余的 `lunar.js` 副本（构建时直接使用 npm 包并内联到 `main.js`）
- 重写 README（中英文），补充截图、常见问题与开发构建说明，完整更新日志拆分至 [CHANGELOG.md](CHANGELOG.md)

### v1.4.2 — 修复问题（2026-09-24）

- 移除设置页顶部的插件名标题（Obsidian 设置页已自带插件名显示）
- 设置页标题与内联样式遵循 Obsidian 官方 DOM API 规范

完整历史版本见 [CHANGELOG.md](CHANGELOG.md)，发行版见 [Releases](https://github.com/Is-Ming/obsidian-note-calendar/releases)。

## 开发与构建

```bash
npm install
npm run dev    # 监听源码并开发构建
npm run build  # 类型检查 + 生产构建，输出 main.js
```

- 源码位于 `src/`，构建配置见 `esbuild.config.mjs`。
- 农历与假日数据通过 npm 包 `lunar-javascript` 引入，构建时由 esbuild 内联进 `main.js`，插件产物完全自包含。

## 依赖与致谢

- [lunar-javascript](https://github.com/6tail/lunar-javascript)（MIT）：农历、节气、节日与法定假日数据；文档见 [6tail.cn](https://6tail.cn/calendar/api.html)
- [Templater](https://github.com/SilentVoid13/Templater)（可选）：笔记模板渲染

## 反馈

这是一个个人业余项目，欢迎在 [GitHub Issues](https://github.com/Is-Ming/obsidian-note-calendar/issues) 反馈问题或提出功能建议。

## TODO LIST

以下功能待实现，后续版本迭代中逐步实现（非顺序），欢迎参与贡献：

- [ ] 功能修复与优化（持续进行）
- [ ] 支持老黄历的显示
- [ ] 支持特定人群日历切换
    - [ ] 支持佛历的显示
    - [ ] 支持道历的显示
- [ ] 多视图支持：月视图、周视图、年视图切换
- [ ] 多容器日历：主区大工作台与独立悬浮窗口
    - [ ] 主区标签大工作台（并排布局）
    - [ ] 日历弹出为独立小窗，查看当日任务/文件，点击可切回主窗口
- [ ] 待办任务关联日历
    - [ ] 支持 Tasks 插件
- [ ] 支持国际化
- [ ] 支持移动端

## License

[MIT](LICENSE) © Ming
