# ATRI -My Dear Moments- · Nintendo Switch 17.0.1 定制主题

一款基于 NX Duo 深度二次适配 **Horizon OS 17.0.1** 的《亚托莉 -我挚爱的时光-》全界面自定义主题包。

![ATRI Switch Theme 2x2 Preview](previews/showcase_banner_2x2.png)

## 界面预览

| 主界面（下层 WP 横向滚动磁贴 + 居中黑色 Dock） | 锁屏界面（清晰原画） |
| :---: | :---: |
| ![Home](previews/showcase_1_home.png) | ![Lock](previews/showcase_2_lock.png) |

| 所有软件（40% 深暗遮罩 + 圆角网格） | 系统设置（恢复左上标题 · 无分割线） |
| :---: | :---: |
| ![All Apps](previews/showcase_3_apps.png) | ![Settings](previews/showcase_4_settings.png) |

## 核心特性
* **适配 HOS 17.0.1**：修复了原版 20.0.0 布局在 17.0.1 上底部功能按钮错位与空洞问题，7 个系统功能按钮（NSO / 新闻 / 商店 / 相册 / 手柄 / 设置 / 休眠）等距精准居中于底部黑色半透明毛玻璃 Dock 栏内。
* **下层 WP 风格横向滚动磁贴**：游戏图标采用 124 × 124 微圆角单行横向无限滚动，整体下移一格（Y = -88，并同步修正 3 个 Bounce 弹跳入场动画），完整避开亚托莉面部与水手领，不含“所有软件”占位槽，保留原版标题字号。
* **高可读性 40% 深暗遮罩**：所有软件、系统设置、用户主页、启动选人、新闻界面统一叠加 40% 深暗遮罩，兼顾亚托莉画面通透度与白色系统字体的清晰度。
* **恢复原系统左上角标题栏**：为设置、用户主页、选人界面恢复了原系统左上角标题，并保持无顶部分割横线的极简视觉。

## 安装方法
1. 前往右侧 **[Releases](https://github.com/lxterminal/ATRI-Switch-Theme/releases/latest)** 下载 ATRI_Switch_Theme_17.0.1_v1.0.0.zip 并解压。
2. 将解压出的 	hemes 和 switch 两个文件夹直接复制到 NS 内存卡**根目录**（已附带支持 17.0.1 离线安装的 NXThemesInstaller.nro v3.0.2）。
3. 在 NS 相册打开 **NXThemesInstaller** -> Themes -> ATRI_NXDuo_WithTitle，按 Y 多选全部 7 个 .nxtheme 后按 A 安装，按 + 重启即可生效。

> **升级提示**：日后更新 NS 系统固件或大气层前，请先在 NXThemesInstaller 中卸载主题（或删除内存卡 /atmosphere/contents/0100000000001000），避免系统版本不匹配导致开机报错。

## 致谢
* 底层布局与动效框架基于 Themezer 社区作品 **NX Duo**（by DarkMan_361985）、**Bounce**（by migush）与 **2Simple**（by Limaaa）二次修改适配。
* 文案以及主题均由Antigravity@Gemini Neon模型生成，已经过老系统实机测试，新系统（17.0.1+）未测试，理论上不会有UI适配问题，但没有虚拟游戏卡UI，请自行添加或等我升级系统再测（划掉）。
