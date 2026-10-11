# FitGround

虚拟试衣（Virtual Try-On）数据集和工具。

## 项目结构

```
FitGround/
├── docs/           # 文档
├── data/           # 数据（需上传至 Hugging Face）
│   ├── raw/        # 原始数据
│   └── processed/  # 处理后数据
├── external/       # 外部资源
└── artifacts/      # 生成物
```

## 数据上传

数据文件请上传至 Hugging Face，而非 GitHub：

```bash
huggingface-cli upload your-username/fitground-data ./data/
```

## 原始数据位置

原始数据仍保留在 `D:\01_work\local-only-data\FitGround\` 目录中。
