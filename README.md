# War3InstructPanel-Dist

War3InstructPanel 的发布仓库：程序与知识库都在这里下载，源码在 [War3InstructPanel](https://github.com/binglanziyu/War3InstructPanel)。

## 这是什么

魔兽争霸 III 对战地图的「聊天指令」面板。80 对战平台开局、魔兽进入读条窗口时，自动弹出当前地图的指令清单，不用再翻地图说明。

## 功能

- 自动识别当前加载的地图（war3.exe 进程 + 平台日志双信号），读条期间即出面板
- 指令清单支持搜索、过滤、历史地图切换与导出
- 知识库外置：首次启动自动下载（约 137 MB），之后只下页级增量补丁，失败自动回退全量
- 攻略与吐槽数据随面板同步最新快照

## 下载

| 内容 | 位置 | 说明 |
| --- | --- | --- |
| 程序 | Releases → `v1.1.0` → `War3InstructPanel.exe` | Windows 免安装，双击运行 |
| 知识库 | Releases → `kb-v1.0.2` → `instruct_kb.sqlite3` | 一般无需手动下载，首次启动自动获取 |
| 数据快照 | Releases → `guides-latest` | 攻略与吐槽数据 |

## 手动更新知识库

```
War3InstructPanel.exe --kb-update
```

知识库默认放在 exe 同目录 `data\\instruct_kb.sqlite3`，目录不可写时退回 `%LOCALAPPDATA%\\War3InstructPanel\\data`。
