# Y2XSEC安全工具箱

<img width="512" height="409" alt="appicon" src="https://github.com/user-attachments/assets/8882f7ba-8e75-4a8a-a31d-b62c8f27ac6f" />


Y2XSEC安全工具箱是一款专为安全从业者打造的工具集成管理平台。基于 **Wails v2** 开发，结合了 Go 的高效后端与现代 Web 前端技术，提供流畅的桌面交互体验。

## ✨ 特性

-   **多环境支持**：内置对 Java 8/11、Python 2/3、命令行工具及 GUI 应用的快速启动支持。
-   **自定义管理**：支持自定义工具分类、工具路径、启动参数及描述。
-   **极简搜索**：毫秒级实时搜索，快速定位所需工具。
-   **个性化界面**：
    -   **多种主题**：内置 浅色 (Light)、深色 (Dark) 及 酷炫的 黑客 (Hacker) 风格主题。
    -   **布局切换**：支持 网格 (Grid) 与 列表 (List) 两种视图模式。
-   **便捷操作**：
    -   **右键菜单**：右键点击工具项可直接打开工具所在的本地目录。
    -   **启动动画**：极具科技感的星空启动界面。
-   **配置同步**：所有配置均持久化存储于本地 JSON 文件中，方便迁移。

## 📸 预览

|                           启动界面                           |                      主界面 (网格视图)                       |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| <img width="724" height="474" alt="image" src="https://github.com/user-attachments/assets/4b67318f-e3c5-4c62-b6c9-c2e293d5637d" />
 | <img width="1480" height="951" alt="image" src="https://github.com/user-attachments/assets/4de30078-58e5-4ea1-a7a6-5387311ac24b" />
 |

|                           列表视图                           |                           主题切换                           |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| <img width="1480" height="951" alt="image" src="https://github.com/user-attachments/assets/8d4daecd-9680-4731-be99-db83d3469ceb" />
 | <img width="1480" height="951" alt="image" src="https://github.com/user-attachments/assets/16271e72-072a-4436-8e9e-d26a0938080a" />
 |

## 🚀 快速开始

### 环境准备

-   **Go**: 1.22 或更高版本
-   **Node.js**: 16+ 及 NPM
-   **Wails CLI**: `go install github.com/wailsapp/wails/v2/cmd/wails@latest`

### 开发与编译

1. 克隆仓库：

   ```bash
   cd y2xsec
   ```

2. 运行开发模式：

   ```bash
   wails dev
   ```

3. 编译正式版：

   ```bash
   wails build
   ```

## 📂 配置文件说明

项目根目录下会自动生成以下配置文件：

-   `tools.json`: 存储所有已添加的工具信息。
-   `categories.json`: 存储工具分类。
-   `settings.json`: 存储本地环境路径（如 Java、Python 的可执行文件路径）。

## 🛠️ 技术栈

-   **Backend**: [Go](https://golang.org/) + [Wails v2](https://wails.io/)
-   **Frontend**: HTML5, CSS3, Vanilla JavaScript
-   **UI Design**: 响应式布局，支持多主题定制

## 📧 联系方式

-   Author: Y2XSEC

---

*如果你觉得这个项目有用，欢迎点个 Star! ⭐*
