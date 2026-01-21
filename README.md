# 生命刻度纪念日计算器 (Life Milestone Calculator)

## 📖 项目介绍

这是一个纯前端的生命纪念日计算器，旨在帮助用户发现生命中那些平凡而独特的时刻。除了传统的生日，它还能为你计算诸如“出生10000天”、“1024程序员节”、“黄金分割日”等充满趣味和意义的生命里程碑。

## ✨ 功能特点

*   **多维度纪念日**：
    *   🔢 **基础数学**：百日、千日、万日纪念等
    *   💻 **极客文化**：1024天（程序员节）、256天（字节日）等
    *   ❤️ **浪漫数字**：520天、1314天、999天等
    *   📐 **趣味数学**：π日 (314天)、黄金分割日 (1618天)
    *   🌱 **人生节点**：18岁成年、30岁而立等
*   **精准计算**：基于 Day.js 进行精确的日期处理，完美支持闰年。
*   **隐私安全**：纯静态页面，所有计算均在本地浏览器完成，绝不上传任何个人数据。
*   **完全离线**：依赖库已本地化，无需联网即可完整使用。
*   **移动端适配**：响应式 UI 设计，在手机和电脑上均有极佳体验。

## 🛠️ 技术栈

*   **HTML5 / CSS3**：原生开发，无构建步骤。
*   **JavaScript (ES6+)**：逻辑处理。
*   **[Day.js](https://day.js.org/)**：轻量级日期处理库（已本地化集成）。

## 🚀 使用方法

### 在线体验
[生命刻度纪念日计算器](https://suhesc.com/MilestoneCalculator/)

### 本地运行
1. 克隆仓库：
   ```bash
   git clone https://github.com/suhe0107/MilestoneCalculator.git
   ```
2. 进入目录：
   ```bash
   cd MilestoneCalculator
   ```
3. 直接使用浏览器打开 `index.html` 文件即可。

## 📂 目录结构

```text
MilestoneCalculator/
├── index.html          # 主程序入口（包含 HTML/CSS/JS 逻辑）
├── js/                 # 本地依赖库
│   ├── dayjs.min.js    # Day.js 核心库
│   └── zh-cn.js        # 中文语言包
└── README.md           # 项目说明文档
```

## 🤝 贡献指南

欢迎提交 Issue 或 Pull Request 来丰富更多的纪念日定义！
在 `index.html` 中的 `milestoneDefinitions` 数组中添加新的对象即可：

```javascript
{ type: 'days', value: 8888, label: '8888发发', category: 'fun' }
```

## 📄 开源协议

本项目采用 [MIT License](https://opensource.org/licenses/MIT) 开源协议。您可以自由地使用、修改和分发本项目。

## 👨‍💻 作者

**TRAE社区蒋文明事业程序员**
