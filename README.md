# ONE PIECE 海洋盛宴 · 简体中文译名补丁

> **免责声明**  
> 本补丁由玩家借助 AI 制作，本人没有编程背景，可能存在错译或兼容问题。<br>游戏及相关素材的权利归各自权利人所有。

本补丁为 Steam 版《ONE PIECE 海洋盛宴》中文翻译补丁，修正了 **971 处简体中文文本**，涵盖角色、地名、部分菜品、建筑和相关对话。例：
| 类别 | 原版译名 | 补丁译名 |
| --- | --- | --- |
| 角色 | 佐罗 | 索隆 |
| 地名 | 玛丽弗德 | 马林梵多 |
| 菜品 | 山智的手抓饭 | 山治的手抓饭 |
| 家具 | 餐桌 [艾格赫德风格] | 餐桌 [蛋头岛风格] |

> [!TIP]
> 游戏内搜索角色时，请使用补丁后的译名。例如攻略写「佐罗」，安装补丁后请搜「索隆」。

## 下载与兼容性

请在右侧的 **Releases** 下载最新的安装 ZIP。

| 补丁版本 | 适用范围 |
| --- | --- |
| [**v0.2.2（最新）**](https://github.com/Azuuureee/opgg-zh-cn-name-fix/releases/tag/v0.2.2) | 适配 Steam ver.1.1.3 更新期间取得的游戏资源，保留此前的 971 处译文。具体兼容性以安装器校验为准。 |
| ~~v0.2.1（旧版）~~ | ~~适用于更新前的游戏资源，2026年11月13日更新后已失效。~~ |

> **Windows 版本已通过实机测试，Steam Deck 尚未测试。**

## 安装方式

1. 完全退出游戏，解压整个安装 ZIP，保留所有配套文件。
2. **Windows Steam**：双击 `Install_Windows.bat`。v0.2.2 版本补丁会自动选择 Steam 默认路径安装。如果出现弹窗，说明游戏没有安装在默认目录，请手动选择包含 `OPGG.exe` 的文件夹。可在 Steam 游戏库右键游戏 → **管理 → 浏览本地文件** 找到该目录。
3. **Steam Deck**：切换到桌面模式，打开 `Install_SteamDeck.desktop`。若无法打开，在解压目录打开 Konsole，运行 `bash Install_SteamDeck.sh`。需要手选时，选择包含 `OPGG.exe` 的文件夹。
4. 安装后从 Steam 启动游戏，使用**简体中文**。

## 还原与反馈

退出游戏后，运行同一版本安装包中的 `Restore_Windows.bat` 或 `Restore_SteamDeck.desktop`。Steam Deck 也可运行 `bash Restore_SteamDeck.sh`。请保留 `OPGG_Data` 中的 `.bak` 备份。若备份丢失，可通过 Steam 的**验证游戏文件完整性**恢复官方资源。

欢迎在 [**Issues**](https://github.com/Azuuureee/opgg-zh-cn-name-fix/issues) 反馈安装或译名问题，请附上 **平台、游戏版本、补丁版本，以及报错或截图**。
