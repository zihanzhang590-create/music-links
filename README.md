# music-links

个人媒体文件的静态托管仓库，主要通过 jsDelivr CDN 生成直链，供其他项目引用图片和音频。

> 文件路径就是链接的一部分，**不要随意移动或重命名已有文件**，否则已经在用的 CDN 链接会失效。

## 怎么用

把文件名套进下面的格式即可：

```text
https://cdn.jsdelivr.net/gh/zihanzhang590-create/music-links@main/<文件名>
```

例如：

```text
https://cdn.jsdelivr.net/gh/zihanzhang590-create/music-links@main/luminous-sword.mp3
```

## 文件索引

### 音频

| 文件 | 说明 |
|---|---|
| `luminous-sword.mp3` | 音频 |
| `the-dragonborn-comes.mp3` | 音频 |
| `the-wolven-storm-priscillas-song.mp3` | 音频 |
| `time-flows-ever-onward.mp3` | 音频 |

### 图片

| 文件 | 说明 |
|---|---|
| `eldran-arrival-mark.jpg` | Eldran 相关图片 |
| `eldran-title-card.jpg` | Eldran 标题卡 |
| `eldran-world-map.png` | Eldran 世界地图 |
| `red-rose-white-thorn-cover.png` | 封面图 |
| `sc-01-ice-dragon-priestess.png` | 场景图 01 |
| `sc-02-rabbit-ear-purse.png` | 场景图 02 |
| `sc-03-forest-reaper.png` | 场景图 03 |
| `sc-04-fox-ear-tavern.png` | 场景图 04 |
| `sc-05-saint-bishop.png` | 场景图 05 |
| `sc-06-two-nuns-herbs.png` | 场景图 06 |
| `sc-07-grand-plaza-dragon.png` | 场景图 07 |

### 其他

| 文件 | 说明 |
|---|---|
| `xxt/XueXiTong-Plus-Android-1.3.5.apk` | Android 安装包（约 50 MB） |

## 说明

- 本仓库只做静态托管，不包含可运行代码。
- 新增文件时请同步更新上面的索引；删除或改名前先确认没有项目还在引用旧链接。
- 仓库内媒体文件的版权归各自权利方所有，本仓库不对其作开源授权。
