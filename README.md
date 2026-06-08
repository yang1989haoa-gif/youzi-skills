# 游资交割单 Skills (Youzi Trading Skills)

> 28位A股顶级游资交割单蒸馏的交易思维框架合集

## 📋 概览

本仓库包含从A股28位顶级游资的真实交割单中提炼出的交易思维框架，以 Hermes Agent Skill 格式组织，可用于AI辅助交易分析。

## 🏷️ 六大交易风格分类

| 分类 | Skill目录 | 风格描述 |
|:-----|:----------|:---------|
| 🎭 情绪流 | `youzi-qingxu-liu` | 以市场情绪周期为核心，判断赚钱效应与亏钱效应的扩散方向 |
| 🐉 龙头战法 | `youzi-longtou-zhanfa` | 专注板块龙头股，龙头有溢价，跟风有折价 |
| 🔄 弱转强 | `youzi-ruozhuanqiang` | 从弱到强的确认点介入，等待转折信号 |
| ⚡ 打板与高频 | `youzi-daban-gaopin` | 涨停板打板、高频交易、极速轮动 |
| 📈 趋势与节点 | `youzi-qushi-jiedian` | 趋势跟踪、小周期节点、半路买点 |
| 🛡️ 防守与复利 | `youzi-fangshou-fuli` | 控制回撤、防守反击、稳定复利 |
| 🎯 独立风格 | `youzi-duli-fengge` | 不属于特定大类的独立交易者 |

## 📂 目录结构

```
youzi-traders/
├── SKILL.md                          # 总览合集
├── youzi-qingxu-liu/                 # 情绪流
│   ├── SKILL.md                      # 分类总览
│   ├── 02-chaoguyangjia/             # 炒股养家
│   ├── 05-niepanchongsheng/          # 涅槃重生
│   └── 17-linghuchong/               # 令狐冲
├── youzi-longtou-zhanfa/             # 龙头战法
│   ├── 06-qiaobangzhu/               # 乔帮主
│   ├── 07-zhaolaoge/                 # 赵老哥
│   └── ...
└── ...
```

## 🚀 使用方式

### 作为 Hermes Agent Skills

将本仓库的 skills 目录链接到 `~/.hermes/skills/` 下即可：

```bash
# 克隆仓库
git clone https://github.com/yang1989haoa-gif/youzi-skills.git

# 软链接到 Hermes skills 目录
for d in youzi-skills/youzi-*; do
  ln -sf "$(pwd)/$d" ~/.hermes/skills/
done
```

### 单独阅读

每个游资的 SKILL.md 包含：
- 📌 交易风格定位
- 🎯 核心选股逻辑
- 💰 买卖点判断
- ⚠️ 风控纪律
- 📊 实战案例提炼

## ⚠️ 免责声明

- 本项目仅用于**学习研究**目的
- 所有内容基于公开交割单数据蒸馏提炼
- **不构成任何投资建议**
- 游资风格有其特定市场环境适用性，切勿盲目模仿

## 📖 数据来源

- 淘股吧公开交割单
- 龙虎榜公开数据
- 游资公开语录与访谈
- 《著名游资实战交割单》等公开出版物
