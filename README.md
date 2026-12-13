使用DSH制作

<img width="415" height="214" alt="popup" src="https://github.com/user-attachments/assets/e3082ed7-0f04-45f8-a959-4c1005ef343b" />
<img width="1000" height="660" alt="editor" src="https://github.com/user-attachments/assets/8b487389-4384-4d63-afcc-2d7852b6639f" />


Live2D Cubism 快捷菜单（W 键） v1.1
=====================================

按 W 在鼠标位置弹出常用命令菜单，点哪条执行哪条，类似 Blender 的 Q 菜单。
支持一台电脑装多个 Cubism 版本，可一次装到多个版本，配置全版本共享。

【安装】
1. 完整解压本压缩包（不要只把 jar 拖出来）。
2. 双击“安装.bat”，会列出检测到的所有 Cubism 版本：

     检测到以下 Live2D Cubism：
       [1] 5.3.05   未安装  D:\Live2D\Live2D Cubism 5.3
       [2] 5.0.00   已安装  D:\Live2D\Live2D Cubism 5.0

     输入编号安装（如 1,3），直接回车=安装全部未安装项，a=全部，m=手动选择目录，q=退出：

   - 直接回车：安装所有“未安装”的版本
   - 输入 a：全部版本（已装的会自动跳过）
   - 输入 1,3 或 1 3：只装指定编号
   - 输入 m：手动选择安装目录（自动扫描不到的绿色版用这个）
3. 重新打开对应版本的 Cubism 编辑器，按 W 即可。

【使用】
- W：在鼠标处弹出快捷菜单；再按 W / Esc / 点菜单外：关闭。
- 点条目：执行对应的原菜单命令（等同你手点菜单）。
- 菜单底部“自定义…”：左边是全部菜单命令（可搜索），
  右边是你的快捷菜单，可添加、移除、上移、下移，保存立即生效。

【配置（所有版本共享一份）】
- 位置：%APPDATA%\Live2DQuickMenu\config.txt
  例如 C:\Users\你的用户名\AppData\Roaming\Live2DQuickMenu\config.txt
- 格式：显示名 <Tab> 菜单路径（层级用 / 分隔），可直接手改。
- 旧版装在安装目录 data\quickmenu 的配置，会在首次启动新版本时自动迁移过来。
- 不同版本菜单有增删时，找不到的命令会在菜单里灰显，不影响其他版本。

【日志】
- %APPDATA%\Live2DQuickMenu\quickmenu.log

【卸载】
双击“卸载.bat”，会**卸载所有已安装的版本**：还原各自的启动脚本、删除 agent。
共享配置和日志会保留，可手动删除 %APPDATA%\Live2DQuickMenu。

【原理与安全】
- 不改 Live2D 主程序 Live2D_Cubism.jar（数字签名保持完好）。
- 只在各版本的 CubismEditor5.bat / CubismEditor5_d3d.bat 里加一行 -javaagent，
  原文件备份为 *.bat.quickmenu-backup。
- 仅对 Cubism 主窗口菜单里的命令生效；输入框里打字按 W 不触发。
- 部分杀毒软件可能对 Java agent 敏感，如被拦截请添加信任。

【兼容性】
- 基于 Live2D Cubism 5.3.05 开发，5.x 系列理论通用（内置 JRE 17）。
- 4.x 未验证，若菜单结构差异较大可能出现部分命令找不到（灰显），不会损坏编辑器。
- 菜单路径是中文标签，若切换界面语言需要在“自定义…”里重新选一遍。

【文件说明】
- quickmenu-agent.jar：功能本体（Java Agent）
- setup.ps1 / 安装.bat / 卸载.bat：安装与卸载
- src/：源码，可自行编译（javac --release 17）
