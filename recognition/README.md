# 卫戍协议识别模板

供 [ArkHarness #135](https://github.com/ArkStrongholdRL/ArkHarness/pull/135) 和 [#136](https://github.com/ArkStrongholdRL/ArkHarness/pull/136) 读取。三个文件可独立使用，读取时使用 `numpy.load(..., allow_pickle=False)`。无需运行数据包内的代码。

| 文件 | 格式 | 内容 |
|---|---|---|
| `reward-templates.npz` | v1 | 300 个低分辨率奖励卡面样本、699 个立绘采样、名条字形和 9 个控件 |
| `shop-templates.npz` | v1 | 699 个立绘采样、91 个装备图标、明暗底色、移动端卡面、名条字形和 12 个控件 |
| `pose-templates.npz` | v2 | 1,372 个小人局部特征及遮罩。每项在 160 × 140 脚点对齐图上取一个 15 × 18 的采样网格，`offsets` 为竖直偏移 0 或 24 像素 |

## 数据和限制

- 依据当前仓库 V3_1_2 的 `chess.json`、`backups.json`、`items.json` 核对。商店与奖励的扩展立绘、棋盘姿态均含 142 个常规身份、73 个备选和 2 个隐藏身份。装备覆盖目录的 70 种图标。索引还保留跨版本竞争项。有效 ID 仍由当前商店和编队决定。
- 姿态来自 217 个默认外观和 278 套服装，共 495 个正面、486 个背面及 391 个补充动作采样。9 个单面外观没有独立背面。小体型等 53 个姿态使用下移窗口。读 v2 需要相应的新版代码。模型词表、候选排名和替补保护仍限制棋盘输出。
- 立绘含初始、精二和皮肤。不同条目可能有相同采样，例如 Sharp 和领主·Sharp。相似度不足以唯一确定身份时需其他证据。不能用资源数推算实战准确率。
- 来源为卫戍协议的游戏美术、公开录播中的局部卡面和控件、Noto Sans SC 渲染的有限游戏名称。文件只含数值数组及游戏标签，不含整帧、音视频、字体文件、模型权重或本地路径。
- 保留了本地可查的 2026-12-23 热更新中阿斯卡纶和逻各斯的新增立绘及双面姿态。承曦格雷伊、烛煌、斩业星熊的更新模型包未在本机缓存，沿用已有外观，无法保证这三份模型与更新后的逐像素一致。控件用录播中可见的商店样式校准，不保证任意主题、分辨率或后续版本。

## 重建和校验

在对应的 ArkHarness 源码目录运行 `python -m tools.build_reward_templates --help`、`python -m tools.build_shop_templates --help` 或 `python -m tools.build_pose_templates --help`。建库需要自行准备合法取得的输入，输出到 `.local/`。替换前复核目录映射、图像来源和留出样本，并同步更新下表。校验值覆盖本次提交的压缩文件。

| 文件 | SHA-256 |
|---|---|
| `reward-templates.npz` | `5923864e6317572309005b222e6101b435ec1acd0ee211280eeee797df13161b` |
| `shop-templates.npz` | `82e1fdeee4c9327cb9353ac3da9c4da4d673fbb72ba02c71af59847474abe95e` |
| `pose-templates.npz` | `b24df4e884a9f68e8a8d3753905a4f317283be5dbd8f5dca196e7fd8f85bc546` |

游戏数据、文字及美术权利归原权利人所有，使用范围见[仓库版权说明](../README.md#版权)。
