# 中国证券报多模态情绪数据集 (CSJ Multimodal Sentiment Dataset)

基于《中国证券报》封面图片与文本的多模态投资者情绪数据集

## 数据来源

- **来源媒体**：《中国证券报》（新华社主管，证监会指定信息披露媒体）
- **时间范围**：2015年1月 - 2025年12月
- **采集方式**：从官网每日下载PDF格式封面，经版面识别提取图片与OCR文本

## 数据处理流程

### 1. PDF 解析与提取
- 使用 **DocLayout-YOLO** 进行版面识别
- 使用 **PyMuPDF** 提取图片内容
- 使用 **PaddleOCR** 提取文本内容

### 2. 三阶段数据清洗
采用渐进式过滤策略：

| 阶段 | 方法 | 过滤数量 | 说明 |
|------|------|---------|------|
| Stage 1 | 关键词过滤 | 199 条 | 去除非财经相关图片 |
| Stage 2 | BERT语义分类 | - | 初步语义筛选 |
| Stage 3 | LLM精细判别 | - | 最终质量把关 |

**清洗结果**：
- 输入总数：47,803 对图文
- 清洗后保留：13,144 对（保留率 27.5%）
- 图文配对率：99.59%

### 3. 多模态情绪分类

使用 **豆包多模态大语言模型** (doubao-seed-2-0-mini-260215) 进行情绪分析：

- **分类策略**：CoT思维链 + LIRA两级判别
- **输出标签**：positive / negative / neutral
- **置信度评分**：0.0 - 1.0

**性能验证**：
- F1 Score: 0.9516
- Accuracy: 0.9331
- 外部验证 (DeepSent): 87.1%

## 数据集内容

### 目录结构

```
CSJ-Multimodal-Sentiment/
├── images/                     # 图片数据
│   └── {year}/{month}/{day}/   # 按日期组织
│       └── {date}_{page}_img{n}.png
├── texts/                      # OCR文本
│   └── {year}/{month}/{day}/   # 按日期组织
│       └── {date}_{page}_img{n}.txt
├── sentiment_results/          # 情绪分析结果
│   ├── photopes_monthly/       # 月度PhotoPes指数
│   ├── textpes_monthly/        # 月度TextPes指数
│   └── cleaned_data.csv        # 完整清洗记录
└── README.md
```

### 文件命名规则

```
{YYYY-MM-DD}_{版面}_p{页码}_img{序号}.{ext}

示例：
2022-01-01_A01_p1_img1.png  # 2022年1月1日 A01版 第1页 第1张图
2022-01-01_A01_p1_img1.txt  # 对应OCR文本
```

### 数据字段说明

**cleaned_data.csv** 字段：

| 字段 | 说明 |
|------|------|
| pair_id | 图文配对ID (YYYYMMDD_版面_img序号) |
| 图片路径 | 图片文件路径 |
| 文字路径 | OCR文本文件路径 |
| 对应文字内容 | OCR提取的文字 |
| 报纸日期 | 出版日期 |
| 版面编号 | 报纸版面 |
| sentiment | 情绪标签 |
| sentiment_confidence | 情绪置信度 |
| sentiment_reason | LLM情绪判断理由 |
| image_type | 图片类型 (活动照片/数据图表/场景照片等) |

## 使用说明

### 下载方式

```bash
git clone https://github.com/你的用户名/CSJ-Multimodal-Sentiment.git
```

### 数据加载示例

```python
import pandas as pd

# 加载清洗记录
df = pd.read_csv('sentiment_results/cleaned_data.csv')

# 查看情绪分布
print(df['sentiment'].value_counts())
```

## 许可证

本项目数据仅供学术研究使用，请勿用于商业目的。

数据来源于《中国证券报》公开出版物，图片版权归原作者及相关机构所有。

## 致谢

方法论参考：
- Obaid & Pukthuanthong (2022) - 图片情绪指数构建方法
- Zhang et al. (2025) - 文本情绪分析方法