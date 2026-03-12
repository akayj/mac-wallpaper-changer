# Mac 壁纸随心换

自动为 macOS 更换高质量壁纸，支持智能推荐与偏好学习。

## 功能

- 🖼️ 多图源支持：Unsplash / Bing 每日精选 / Picsum
- 🔍 按关键词搜索壁纸（如"上海夜景"、"mountain sunset"）
- ⭐ 壁纸评分与偏好统计
- 🤖 基于评分历史智能推荐
- ⏰ 支持定时自动更换（cron）
- 🍎 兼容 macOS Tahoe (26+)

## 环境要求

- macOS
- [uv](https://github.com/astral-sh/uv)（Python 包管理器）

## 快速开始

```bash
# 进入技能目录
cd mwc

# 换一张随机壁纸
uv run scripts/change.py

# 按主题搜索
uv run scripts/change.py --query "Shanghai rain"

# 给当前壁纸评分
uv run scripts/preference.py add

# 查看推荐
uv run scripts/recommend.py
```

## 目录结构

```
mwc/
├── SKILL.md              # AI 技能指令
├── scripts/              # 核心脚本
│   ├── change.py         # 更换壁纸
│   ├── recommend.py      # 智能推荐
│   ├── preference.py     # 偏好管理
│   ├── daily.py          # 定时任务入口
│   └── loc.py            # 位置配置
├── references/           # 配置文档
└── assets/               # 模板文件
```

## 数据存储

壁纸和评分数据保存在 `~/wallpaper-daily/`：
- `YYYY-MM-DD/` - 按日期存放的壁纸
- `preferences.parquet` - 评分记录
- `logs/` - 运行日志

## 定时任务

```bash
# 每天 10:30 自动更换壁纸
30 10 * * * cd /path/to/mwc && uv run scripts/change.py
```

## License

MIT
