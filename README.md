# 浙江大学课程报告 LaTeX 模板

一个专门为浙江大学学生设计的课程报告 LaTeX 模板，适用于本科和研究生阶段的课程作业报告。

## 📋 简介

本模板基于中文 `ctexart` 文档类，遵循浙江大学课程报告的基本格式要求，包含了页眉页脚、标题页、摘要、目录等标准学术报告元素。模板配置简洁，使用方便，能够帮助快速生成规范的课程报告。

## 🚀 特性

- 🎯 **专为浙大设计**: 符合浙江大学课程报告格式要求
- 📝 **中文友好**: 基于 ctex 宏包，完美支持中文排版
- 🎨 **样式美观**: 包含规范的页眉页脚和标题页设计
- 📊 **图表支持**: 完美支持图表插入和编号
- 🔗 **参考文献**: 集成 GB/T 7714-2005 引用格式
- 📑 **文档结构**: 支持章节、摘要、关键词等标准结构
- 🛠️ **易于配置**: 参数化设计，方便个性化调整

## 📁 项目结构

```
.
├── README.md              # 项目说明文档
├── report.tex             # 主文档文件（示例）
├── gbt7714-2005.bst      # 国标参考文献样式文件
├── proteomics-course.bib  # 参考文献数据库文件
├── pics/                 # 图片目录
│   └── (存放图片文件)
├── template/             # 模板文件目录
│   ├── settings.tex      # 基本设置和宏包配置
│   └── titlepage.tex     # 标题页模板
└── 高旭帆-12207134-蛋白质组学.pdf  # 示例 PDF 输出
```

## 🛠️ 使用方法

### 1. 基本使用

```bash
# 克隆模板
git clone <repository-url>
cd zju-course-report-template

# 复制主文档进行编辑
cp report.tex your-report.tex

# 编辑你的报告
vim your-report.tex
```

### 2. 编译文档

```bash
# 使用 XeLaTeX 编译（推荐）
xelatex your-report.tex
bibtex your-report
xelatex your-report.tex
xelatex your-report.tex
```

### 3. 文档配置

在主文档中设置以下信息：

```latex
\title{你的报告标题}
\author{你的姓名}
\stuId{学号}
\major{专业}
\college{学院}
\course{课程名称}
\date{提交日期}
\myabstract{报告摘要}
\mykeywords{关键词1；关键词2；关键词3}
```

## 📝 模板说明

### 主要文件

- **report.tex**: 主文档模板，包含完整的示例内容
- **template/settings.tex**: 基础设置文件，包含所有必要的宏包配置
- **template/titlepage.tex**: 标题页模板，生成规范的报告标题页

### 核心功能

- **自动页眉页脚**: 显示章节标题和页码
- **中英文混排**: 支持 Unicode 字符和英文内容
- **图表管理**: 自动编号和交叉引用
- **参考文献**: 支持 BibTeX 文献管理
- **数学公式**: 完整的数学符号和公式支持
- **表格功能**: 支持复杂表格和长表格

### 使用注意事项

1. 确保系统安装了 XeLaTeX 或 LuaLaTeX
2. 中文内容使用 ctex 宏包处理
3. 参考文献使用 BibTeX 管理
4. 图片放在 `pics/` 目录下
5. 参考文献数据放在 `.bib` 文件中

## 🔧 自定义配置

如需修改模板样式，可以编辑 `template/settings.tex` 文件：

- 页边距调整: 修改 `geometry` 宏包参数
- 字体大小: 修改 `zihao=-4` 参数
- 行距设置: 修改 `setspace` 宏包配置
- 页眉页脚: 修改 `fancyhdr` 宏包设置

## 📄 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE) 文件。

## 👥 贡献

欢迎提交 Issue 和 Pull Request 来改进模板！

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 创建 GitHub Issue
- 发送邮件至 gxf1212@zju.edu.cn

---

**提示**: 本模板适用于浙江大学各院系的课程报告，建议根据具体课程要求进行适当调整。