# ArkHarness-static

[ArkHarness](https://github.com/ArkStrongholdRL/ArkHarness) 使用的静态数据，以子模块挂在 `assets/static`。

| 目录 | 内容 |
|---|---|
| `data/catalog-newsim.json` | V3_1_2 游戏数据目录，由 ArkHarness 的 `tools/export_catalog.mjs` 从引擎导出 |
| `data/act3autochess-v3_1_2/` | V3_1_2 游戏数据表，ArkGuardRL-Core 和识别模块直接读取 |
| `alpha-ark/` | Core 0.4.2 实战用表，由 [prepare_data.py](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/blob/v0.4.2/tools/prepare_data.py) 使用 Stronghold-Protocol r129 和 AlphaArk v0.3.2 生成，许可见目录内的 NOTICE.md |
| `resource/image/`、`resource_pc/image/` | MaaFramework 通用模板和 PC 覆盖模板 |
| [`recognition/`](recognition/README.md) | 卫戍协议商店、合成奖励、棋盘和备战区的模板索引，含格式和校验值 |
| `ocr/` | 游戏文字识别模型、配套字典及[第三方声明](ocr/NOTICE.md) |
| `commander/` | 指挥官头像，文件名是指挥官名字的 SHA-256 |

更新时先在这里提交，再到 ArkHarness 更新子模块指向的提交。

## 版权

`ocr/rec.onnx` 和 `ocr/keys.txt` 由 ArkHarness 基于 PaddleOCR 和 MaaCommonAssets 的资源修改。上游版权、许可全文和修改说明见 [OCR 第三方声明](ocr/NOTICE.md)。

本项目是非官方的同人项目，与上海鹰角网络科技有限公司没有关联。游戏数据、文字和图片的著作权归上海鹰角网络科技有限公司所有，这里仅供学习和研究，请勿用于商业用途，也不授予任何素材相关的权利。权利人如有异议，请提 Issue，我们会尽快移除。
