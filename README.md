# 车长不二-战场纪要（chezhang-BattleLedger）

魔兽世界无限服（WoW Forever）战场记录插件：记录战歌峡谷旗子时间线、携旗 / 归还、旗手伤害，据点 40 码守护等数据；每场战场结束后，由桌面上传器自动把战报上传到战场纪要网站。

当前版本：**v1.3.8**（适用 Windows 10/11）

## 下载

| 文件 | 用途 |
|---|---|
| `chezhang-BattleLedger-1.3.8.zip` | 纯插件包：解压得到 `chezhang-BattleLedger` 文件夹，放进 `Interface\AddOns` 即可 |
| `BattleLedger-1.3.8.zip` | 完整包：插件 + 自动上传器 + 上传器源码 + 完整安装说明 |
| `BattleLedgerUploader.exe` | 单文件自动上传器，双击运行，无需安装 |
| `SHA256SUMS.txt` | 以上文件的 SHA-256 校验值 |

也可以从本仓库的 Releases 页面下载。

## 安装

1. 完全退出游戏；
2. 解压 `chezhang-BattleLedger-1.3.8.zip`，把整个 `chezhang-BattleLedger` 文件夹复制到 `<游戏目录>\Interface\AddOns\`，最终路径形如 `...\Interface\AddOns\chezhang-BattleLedger\chezhang-BattleLedger.toc`；
3. 启动游戏，在角色选择界面确认插件列表中出现 **车长不二-战场纪要**，并勾选"加载过期插件"；
4. 进游戏在聊天框输入 `/bgr` 打开面板，填写网站账号页显示的 UID 和 KEY，再输入 `/bgr save` 并 `/reload`；
5. 运行 `BattleLedgerUploader.exe`：它会自动找到游戏目录并监视存档，战报落盘后几秒内自动上传（落盘方式见下一节，必读）。

## 更新记录

- **2026-12-08 上传器更新（Release v1.3.9）**：自动上传器新增已上传日志跳过——已经上传过的战斗日志会被自动跳过，不再重复进入上传队列。插件本体仍为 1.3.8；已安装的玩家只需下载新的 `BattleLedgerUploader.exe` 替换旧文件即可。注意：完整包 `BattleLedger-1.3.8.zip` 内仍是旧版上传器（与包内附的上传器源码配套），完整包用户同样单独下载新 exe 替换即可。

## 关于自动上传（必读）

**战场结束、出战场后，需要 `/reload` 一下（或小退 / 退出游戏），才能触发自动上传器上传战斗日志。**

原因：魔兽世界的插件必须在 `/reload` 或退出游戏之后，才会把数据（SavedVariables）保存到磁盘上；本插件的战斗日志正是通过这种保存方式储存的。所以战场打完后，日志还只存在于游戏内存里，上传器在磁盘上读不到新战报；执行一次 `/reload` 让存档落盘后，上传器随即自动读取并上传，无需其他操作。

**建议：每一场战场结束后都 `/reload` 一下**，确保每场战报都及时落盘上传，不积压、不漏传。

完整安装与使用说明见 `BattleLedger-1.3.8.zip` 内的 `README.md`；更新记录见其中的 `CHANGELOG.md`。

> UID / KEY 是账号凭据，不要发到公开群、公开 issue 或截图里。
