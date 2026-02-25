# 识字小报 Prompt 模板说明

## Prompt 模板

```
A colorful children's educational literacy poster for the Chinese character "{char}".
The poster features:
- The character "{char}" displayed very large and bold in the center top area
- The pinyin "{pinyin}" with tone marks displayed clearly below the character
- A cute {style} illustration of {meaning}
- Bright cheerful colors, soft pastel background
- Child-friendly design with rounded borders and decorative stars and clouds
- Clean layout designed for children ages 3-8
- No other text or words besides the character and pinyin
```

## 模板变量

| 变量 | 说明 | 示例 |
|------|------|------|
| `{char}` | 目标汉字 | 大 |
| `{pinyin}` | 带声调拼音 | dà |
| `{style}` | 画风描述 | cute cartoon |
| `{meaning}` | 具象化视觉描述 | a large friendly elephant standing tall next to a tiny mouse |

## 画风选项

| 选项 | style 值 | 说明 |
|------|----------|------|
| 卡通风 | cute cartoon | 默认，可爱卡通插画 |
| 水彩风 | soft watercolor painting | 柔和水彩画效果 |
| 蜡笔画 | colorful crayon drawing | 彩色蜡笔绘画风格 |
| 剪纸风 | traditional Chinese paper-cut art | 传统中国剪纸艺术 |

## 汉字字典

内置约 300 个常用汉字的拼音和视觉描述，覆盖以下类别：

- **自然** (30): 天、地、日、月、星、山、水、火、风、雨...
- **动物** (30): 鱼、鸟、虫、马、牛、羊、猪、狗、猫...
- **人体** (10): 人、口、手、足、目、耳、头、心...
- **数字** (13): 一至十、百、千、万
- **大小方位** (19): 大、小、上、下、左、右、高、低...
- **颜色** (10): 红、黄、蓝、绿、白、黑、紫、粉、金、银
- **家庭** (16): 爸、妈、爷、奶、哥、姐、弟、妹...
- **食物** (20): 米、面、饭、菜、肉、蛋、茶、糖...
- **动作** (30): 走、跑、跳、飞、看、听、说、读、写...
- **学校** (9): 学、校、书、笔、纸、字、课、老、师
- **生活物品** (26): 车、船、门、窗、床、桌、灯...
- **时间天气** (13): 春、夏、秋、冬、早、晚、晴...
- **情感形容** (26): 好、美、快、慢、爱、乐...
- **常用词** (70+): 的、了、不、是、有、在、我、你、他...

## 兜底处理

对于字典中未收录的汉字，使用通用描述：

```
meaning = `something that visually represents the Chinese character "${char}"`
```

同时前端会弹出 toast 提示用户该字不在字典中。

## API 调用参数

使用 Nano Banana Pro 模型 (`nano-banana-pro`)：

- **aspect_ratio**: 建议 `3:4`（竖版），适合识字海报
- **resolution**: 建议 `2K`，清晰度和速度平衡
- **output_format**: `png` 或 `jpg`
