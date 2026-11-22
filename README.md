# Whirlpool YU-RIS JoyFix

[English](README.en.md)

专门用于修复 **Whirlpool（漩涡社）部分老版 32 位 YU-RIS 引擎游戏**在未连接手柄时出现**菜单、转场及画面持续卡顿**的小工具。

### 它是怎么修好的？

部分旧版 YU-RIS 游戏在运行期间会不断调用 Windows 接口检查手柄状态。在部分系统环境下，没插手柄时这种高频轮询会占用大量系统资源，导致游戏一卡一卡的。

本工具会向游戏主程序（`.exe`）写入一小段补丁，**让游戏以为已经连上了手柄（且没有任何按键输入）**，从而彻底停止无意义的设备轮询。无需安装虚拟手柄驱动，也不会修改游戏存档。

> [!WARNING]
> **使用前请注意：**
> - 本项目仅为个人学习与研究用途，由 AI 辅助（vibe coding）完成，尚未经过全面严格的测试，**请自行评估风险并验证结果**。
> - **开始前请务必手动备份游戏主程序和存档**（工具自带的自动备份仅用于便捷还原，不能替代你的独立备份）。
> - 打完补丁后，**游戏将无法再响应真实手柄输入**（键鼠操作不受影响）。
> - 本工具面向漩涡社部分旧作开发，不承诺支持该社全部作品或其他厂商的 YU-RIS 游戏。

---

## 快速使用（无需安装 Python）

1. 前往本仓库的 **[Releases](https://github.com/perciya513/whirlpool-yuris-joyfix/releases)** 页面，下载 `Whirlpool-YURIS-JoyFix-windows-x64.zip` 并解压。
2. **先关闭目标游戏**，手动备份游戏主程序（`.exe`）和存档。
3. 双击运行 `Whirlpool-YURIS-JoyFix.exe`，点击 **“选择…”** 选中游戏主程序。
4. 先点击 **“只检查兼容性”**；确认匹配后，再点击 **“安装补丁”**。
5. 正常启动游戏，检查菜单与转场是否恢复流畅。

---

## 测试记录

| 游戏 | 主程序 | 测试结果 |
| --- | --- | --- |
| pieces / 候鸟的梦 | `pieces_chs.exe` | 实机运行通过：菜单与转场恢复流畅，键鼠输入正常，安装与恢复测试通过 |
| Pieces 揺り籠のカナリア | `pieces_canary.exe` | 实机运行通过：代码特征匹配、安装与恢复测试通过，打补丁后运行正常 |
| Slobbish Dragon Princess | `drapri.exe` | 实机运行通过：代码特征匹配、安装与恢复测试通过，打补丁后运行正常 |

> 不同发行版本或汉化补丁可能存在差异，请以工具内的兼容性检测结果为准。“检测通过”仅代表程序特征匹配，不代表已完整通关测试全流程剧情。底层原理与校验哈希详见 [技术说明](docs/TECHNICAL.md)。

---

## 卸载与恢复原程序

安装补丁时，工具会在游戏主程序**同目录下**自动生成两个文件，请务必保留：

- `游戏名.exe.joyfix-original.bak`（原程序备份）
- `游戏名.exe.joyfix.json`（校验与补丁记录）

**恢复步骤**：先关闭游戏 → 打开工具并选中同一个 `.exe` → 点击 **“恢复原程序”**。  
恢复前后工具都会校验 SHA-256；如果打补丁后游戏曾被更新或被其他补丁修改过，工具会拒绝覆盖，以防误损文件。

---

## 从源码运行

需要 Python 3.11+：

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt

# 启动图形界面
.venv\Scripts\python -m yuris_joyfix

# 或使用命令行（支持 scan / install / restore）
.venv\Scripts\python -m yuris_joyfix scan "D:\Games\Example\game.exe"
.venv\Scripts\python -m yuris_joyfix install "D:\Games\Example\game.exe"
.venv\Scripts\python -m yuris_joyfix restore "D:\Games\Example\game.exe"
```

开发、测试与打包方式参见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 声明与许可

- 本项目源码采用 [MIT 许可证](LICENSE)，第三方依赖遵循各自许可证。
- 本仓库不包含任何游戏本体、素材或存档，与 Whirlpool 及 YU-RIS 官方无任何隶属关系。
- 使用本工具造成的任何风险或损失由使用者自行承担。
