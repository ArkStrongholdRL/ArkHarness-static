# OCR 第三方资源声明

## 来源和许可

- [PaddlePaddle PP-OCRv6 small 文字识别模型](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec) 采用 [Apache License 2.0](Apache-2.0-PaddleOCR.txt)。Copyright (c) 2016 PaddlePaddle Authors. All Rights Reserved.
- [MaaCommonAssets 的 ONNX 转换版本及字典](https://github.com/MaaXYZ/MaaCommonAssets/tree/dabcd4681ac990dc4361de26416d986abd80e4aa/OCR/ppocr_v6/small) 来自提交 `dabcd4681ac990dc4361de26416d986abd80e4aa`。MaaCommonAssets 采用 [MIT License](MIT-MaaCommonAssets.txt)。Copyright (c) 2023 MAA.

## ArkHarness 的修改

ArkHarness 使用 `tools/build_global_ocr.py` 修改了以下两个文件。

- `rec.onnx` 裁剪了 CTC 输出层的权重和偏置，保留空白和空格类别，并在 Softmax 前增加可选的字符掩码。默认掩码为零。
- `keys.txt` 从上游字典中按原顺序选取 2,254 个字符，与裁剪后的输出类别一一对应。
