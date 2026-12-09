# Actual Outcome Preview — a WYSIWYG combat preview mod for *Unity of Command II*

**中文说明见下方 [中文简介](#中文简介)。**

See this battle before you commit.

Expected losses help you judge the odds. When you are ready to attack, you may
want to know something more specific: **what happens this time?**

This mod adds actual-outcome previews to supported engagements in *Unity of
Command II*. It caches the game's original preparation result and reuses that
result for the subsequent action, so the preview and the action agree. It keeps
the original combat formulas — this is **not** a low-randomness combat
overhaul.

---

## Releases

| Version | Status | Notes |
|---|---|---|
| `2.1.0` | **Current** | Can share one game folder with the *Extra Special Unit Traits* mod and with *Undo Everything*; fixes preview/action mismatches found in a December audit. |
| `2.0.0` | Previous | Ships with an installer, and can share one game folder with the Extra Special Unit Traits mod. |
| `1.9.0` | Previous | Landings, airborne drops, the air-attack family, naval bombardment and the tactical cards now show the actual outcome, and a preview that falls back to the estimate says so. |
| `1.8.3-preview-mode-localization` | Previous | English / Chinese / German / Russian option names and native tooltips; verified against the registered Windows baseline. |

Download the package from the [Releases page](https://github.com/misprit/uoc2-actual-outcome/releases).
Each release contains the package ZIP and a `.zip.sha256` checksum file; the ZIP
itself also carries a `SHA256SUMS.txt` for its contents. Please verify the
checksum before installing.

> **This repository contains no game files.** It holds release packages and
> installation instructions only. You need your own copy of the game.
> The **package** does carry copies of the original files it replaces, so that
> the uninstaller can put them back without touching Steam's verification.

---

## Three ways to preview

The selector sits next to the **Language** option in the main menu and in the
in-game options panel. Your choice is stored in a mod-specific preference file;
the mod never extends the vanilla settings or save-game formats.

| Mode | Behaviour |
|---|---|
| **Vanilla** | The original probability / expected-outcome preview. |
| **Actual Outcome** | The actual result of supported engagements. Toggling fog-of-war visibility does not change the preview mode. |
| **Fusion** *(default until you save a setting)* | Vanilla while the fog-of-war display is **on**; Actual Outcome while it is **off**. |

Fusion follows the game's **real** fog-of-war display state, not the physical
`F` key. If you rebound the fog-of-war hotkey, your own binding still works.

Mode names and native tooltips are available in **English, Chinese, German and
Russian**.

Switching preview modes or toggling fog of war draws **no additional random
numbers**. Neither is a "reroll" button.

---

## Scope

**Currently supported**

1. Regular ground combat from the unit's actual current position.
2. HQ Pindown.
3. HQ Suppressive Fire.
4. HQ Set-Piece Attack.
5. Assault crossings.
6. Amphibious landings, previewed on the cell you aim at.
7. Airborne drops, previewed on the cell you choose.
8. Air attacks: plain air attack, saturation strike, flying artillery and
   precision bombing.
9. Naval bombardment, previewed with the setting the bombardment itself uses.
10. Tactical cards: tactical para drop and tactical naval assault, including the
    divisional variants.

Previews include information on retreats, trapped units, overrun, city
destruction, fortifications and entrenchments.

**When a preview falls back.** If an exact preview cannot be prepared, this
release says so instead of quietly showing a probability estimate: map labels
switch to a distinct colour and the combat sheet names the estimate. A coloured
label or a named estimate means "this one is not the exact result". The action
itself still works.

**Not included**

- Exact previews for hypothetical movement destinations. Movement-hover
  previews deliberately keep the vanilla estimate, so you can compare
  positions; after moving, supported engagements at the unit's real position
  use your selected mode.
- Other action paths are not guaranteed.

**Sharing a game folder with another mod.** From 2.0.0 on, this mod and the
*Extra Special Unit Traits* mod use the same neutral engine files: both can be
installed into one game folder, the install order does not matter, and removing
one of them does not break the other. When both are removed and no other mod is
installed, the shared files return to the original and the game is the original
game again.

From 2.1.0 on, this mod can also be installed into the same game folder as
*Undo Everything*. The two mods do not hide each other's undo hooks any more,
so the install order does not matter; this combination was verified in one game
folder with both mods installed.

**L-key integration.** The game's existing "Hide Map Labels" action (default
`L`) is retained. During eligible player action phases, each valid press also
discards one random value and clears cached previews so you can look again.
It does not reset the random seed, it does not guarantee a different number,
and it is inactive during AI turns, history playback and deployment.

---

## Installation

> **Manual installation is required.** Subscribing on the Steam Workshop does
> **not** install the mod, and unsubscribing does **not** undo a manual
> install. From 2.0.0 on, the package carries an installer, so you no longer
> copy files by hand.

1. **Exit the game completely.**
2. **Extract the downloaded ZIP** into a separate temporary folder. It contains
   `安装.bat` (install), `回退.bat` (undo) and `清理.bat` (uninstall), together
   with the files and both installation guides.
3. **Double-click `安装.bat`.** The installer finds the game folder in your
   Steam library, checks that the game files are the ones this release was
   built for (a learning copy, an older build or a file another mod changed is
   refused and nothing is changed), backs up what it replaces, writes the files
   of the mod and then verifies every file and reports the result.
4. The installer writes to **two** places: the game root (`lib`, `_packages`)
   and the user package folder `%LOCALAPPDATA%\.uoc2\_packages\actual_outcome\`.
   It creates the second one if it is missing.
5. Launch the game and confirm that the preview mode selector appears to the
   right of the **Language** option.
6. Open a scenario you know, then compare a preview with the executed result
   for a supported engagement from a unit's actual position.

The package contains a file manifest (`product-listing.json`) listing all
**18 managed files**: seven replacements and eleven new files. Two more files
(`actions/hq_combat.pyc` and `router_units.pyc`) are version-checked but never
installed — they must stay in their original state.

### Upgrading

Just run the new `安装.bat`. It recognises the files that earlier versions of
this mod wrote and replaces them, restores the original base `tooltips.yml` and
moves the four old localisation files of the 1.8.3 layout into the backup
folder. You do **not** have to uninstall the old version first. If you
subscribed to an older release on the Workshop, unsubscribe and subscribe
again so Steam clears the old download folder.

### Undoing and uninstalling

* `回退.bat` puts the game back into the state it was in **before** this
  installation: replaced files return to the bytes that were there then (not
  necessarily the original — if another mod had changed them, those come
  back), moved files return to their place and files this installation created
  are removed.
* `清理.bat` **uninstalls this mod**: the original game files are restored
  from the copies inside the package (so Steam's verification is not needed
  and other mods are not overwritten) and the files this mod added are
  removed. Files you changed yourself are kept and listed. When no other mod
  is installed, the game returns to its original state afterwards.

> **Never delete the entire `lib`, `_packages` or `base` directory.**

The mod-specific settings file `uoc2_wysiwyg_settings.yml` in the game's user
data folder may be left in place; it cannot do anything on its own once the mod
is uninstalled. Remove or rename only that file to reset the preferences. Do
not delete your save-game folder.

---

## Troubleshooting

**The preview mode selector is missing.** Check whether you copied an extra
folder level, installed into the wrong Steam Library, or whether a game update,
file verification or another mod overwrote the files. Do not overwrite files
at random.

**The preview still shows probabilities.** Check the selected preview mode, the
fog-of-war state, whether you are hovering over a possible movement
destination, and whether the action is supported at all.

**The game reports an error on startup.** Exit the game, keep the error details
and the current files, then restore the game using the uninstall instructions.
Never replace files while the game is running.

**The F or L hotkey does not work.** Your input method may be intercepting the
key. Switch to an English input and check whether other game hotkeys work.

---

## Compatibility

Validated against the registered Windows baseline for this version only.
Compatibility with later game updates, other platforms, or other code mods that
replace the same files is **not** guaranteed. The *Extra Special Unit Traits*
mod is a known-good combination: both mods are built on the same shared
protocol and were verified together in one game folder. *Undo Everything* is a
known-good combination from 2.1.0 on, verified with both mods in one game
folder.

---

## Feedback

Please include: game version and platform, language, mod version, preview mode,
fog-of-war state, combat type, the sequence of actions, the difference between
the preview and the actual outcome, any other mods installed, and screenshots
or logs.

---

## License

The mod's own source files and this repository's documentation are released
under the MIT License — see [LICENSE](LICENSE).

The mod **replaces and adds files inside the game's own installation
directory**. Those game files remain the property of their respective
copyright holders. From 2.0.0 on, the release package also carries copies of
the original files it replaces, so that the uninstaller can put them back
without Steam's verification; those copies remain the property of their
copyright holders as well. Please read [NOTICE.md](NOTICE.md) for the full
attribution and disclaimer.

---

## Credits

* *Unity of Command II* is developed by **Chancellors Foundry** and published by
  **Matrix Games**. This project is a fan-made modification and is not
  affiliated with, endorsed by, or supported by either party.
* The build and verification tooling uses **PyYAML** (MIT License).
* The Chinese, English, German and Russian option strings and native tooltips
  are provided by this project.

---

# 中文简介

**下令之前，先看清这一仗。**

"预计损失"适合判断实力；但准备点击进攻时，你也许更想知道：**这一次究竟会怎样？**

本 Mod 为 *Unity of Command II* 提供所见即所得战斗预览：在支持的交战中，预览缓存原版准备结果，随后行动复用同一结果，让预览与实际结果一致。**保留原版战斗公式，不把战斗改成低随机。**

## 下载

当前版本 **2.1.0**，请前往
[Releases 页面](https://github.com/misprit/uoc2-actual-outcome/releases) 下载。
每个 release 包含 ZIP 与 `.zip.sha256`，ZIP 内另有 `SHA256SUMS.txt`，安装前请自行校验。

2.1.0 相对 2.0.0：可以与《全可撤销》（Undo Everything）装进同一个游戏目录；并修复了若干会让预览与实际结算不一致的情况。

> **本仓库不含任何游戏文件**，只提供发布包与安装说明；你需要自备游戏。
> **发布包内**含有它所替换的原版文件副本，供卸载程序还原用。

## 三种预览，一个选项

选项位于主菜单／游戏内选项的**语言选择框右侧**，选择保存在 Mod 私有设置中，
不扩展原版设置或存档格式。模式名称与原生悬停提示支持**英／中／德／俄**。

| 模式 | 行为 |
|---|---|
| 原版预览 | 保留原版概率与期望值。 |
| 所见即所得预览 | 查看受支持交战的实际结果；切换战争迷雾显示不改变预览模式。 |
| 融合模式 | 战争迷雾显示**开启**时看原版，**关闭**时看实际结果。 |

融合模式跟随战争迷雾功能的**真实状态**，不限于默认 `F` 快捷键；重绑快捷键后依然有效。
切换模式或切换战争迷雾**不会额外消耗随机数**，它不是"重抽"按钮。

## 当前范围

**已支持**：实际当前位置的普通地面战斗、HQ pindown、HQ 压制射击、HQ 定位攻击、
强渡、登陆（按你瞄定的那一格）、普通空降（按你选的落格）、空袭族（普通空袭／
饱和打击／空中炮击／精确轰炸）、舰炮轰炸（预览口径与实际结算一致），以及战术卡牌
（战术空降／战术舰炮，含师级卡）；包含撤退、被困、奇袭及城市／工事／堑壕相关
预览显示整理。

**预览失败会明说**：某个交战的精确预览备不出来时，本版不会悄悄显示概率估计——
地图标签改用另一种颜色显示，战斗面板会注明这是原版估计。看到异色标签或面板上的
“原版估计”字样，就是这一格不是确定结果；行动本身仍可正常执行。

**不包含**：移动落点的精确预览（移动悬停保留原版期望值，方便比较位置；实际移动后
再按所选模式查看当前位置交战）；其他未列出的路径不作保证。**本 Mod 不是新战斗规则。**

**可以和别的 Mod 一起装**：2.0.0 起，本 Mod 与《额外特种兵词条 mod》共用同一套引擎文件，
可以装进同一个游戏目录，先装后装都一样，卸载其中一个不影响另一个；两个都卸载、且游戏里
没有别的 Mod 时，游戏回到原版。2.1.0 起，本 Mod 也可以与《全可撤销》（Undo Everything）
装进同一个游戏目录，两者不再互相遮蔽撤销钩子，先装后装都一样；该组合已在双 Mod 同装下实测。

**L 键联动**：原有隐藏地图标签功能（默认 `L`）保留，并在允许的玩家行动阶段联动
消耗一个随机值、清除旧预览供重新查看。它不重置种子，不保证每次数字改变，
且在 AI 回合、历史回放与部署阶段不生效。

## 安装前必读：本版本需要手动安装

订阅工坊**不等于安装**，取消订阅**不等于卸载**。详细步骤见上方英文说明与包内
`README-Installmethod.txt`／`必看-中文安装说明.txt`：

1. 完全退出游戏，把压缩包完整解压到单独的临时文件夹。
2. 双击 **安装.bat**：它会自己找到 Steam 库里的游戏目录、核对游戏文件、备份并写入，
   装完逐个文件核对并如实报告。
3. 它写入两个位置：游戏根目录（`lib`、`_packages`）与用户包目录
   `%LOCALAPPDATA%\.uoc2\_packages\actual_outcome\`。
4. 启动游戏，在语言选项右侧选择预览模式。

想反悔用 **回退.bat**（回到安装前的样子），彻底不要了用 **清理.bat**（卸载本 Mod）。
从旧版本升级：直接运行新版 `安装.bat` 即可，不必先卸载。**不要删除整个目录**。

## 兼容性

按登记的 Windows 基线验收。不保证适配后续游戏更新、其他平台，或覆盖同名文件的其他 Mod。

## 反馈

请附游戏版本、语言、模式、战争迷雾状态、战斗类型、操作步骤、预览与实际结果的差异、
其他 Mod，以及截图／日志。

## 许可与致谢

本仓库的文档与本项目原创源文件采用 MIT 许可（见 [LICENSE](LICENSE)）。本 Mod
**替换并新增游戏安装目录内的文件**，这些游戏文件的所有权仍属各自权利人。2.0.0 的发布包
内含它所替换的原版文件副本，供卸载程序还原用；这些副本的所有权同样属各自权利人。
完整署名与免责声明见 [NOTICE.md](NOTICE.md)。

*《Unity of Command II》由 **Chancellors Foundry** 开发、**Matrix Games** 发行。
本项目为非官方粉丝修改，与两方无隶属、认可或支持关系。

