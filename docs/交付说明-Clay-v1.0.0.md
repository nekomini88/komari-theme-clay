# Clay 主题交付说明（v1.0.0）

- 主题名：Clay
- 短名 / 主题目录：`Clay`
- 版本：`1.0.0`
- 作者：Nekomini
- 仓库：https://github.com/nekomini88/komari-theme-clay
- 适用：Komari Monitor（`komari-web` 主题包，包含 `komari-theme.json` + `dist/`）

## 定位与设计

奶油底 + 粉彩蓬松卡 + 黏土内外柔影的 Komari Monitor 主题。

- 背景：奶油底 `#FFF6EC`
- 粉彩卡：桃 `#FFD6C2` / 薄荷 `#C8EAD3` / 天蓝 `#C7E3F5` / 鹅黄 `#FFE9A8`
- 文字：深梅 `#3D2B3F`，次级 `#6C5568`，弱化 `#685463`
- 强调：黏土紫 `#6D4FC4`（按钮渐变 `#7456CF → #5B3FB5`）
- 环形仪表：桃橙 / 薄荷绿 / 天蓝 / 鹅黄，粗圆头描边

- 大圆角卡片（30px）配内阴影高光与外柔影，顶部导航、状态条、搜索框、分段控件均为黏土胶囊
- KPI 四卡分别使用桃/薄荷/天蓝/鹅黄粉彩底，环轨为白色半透明粗环
- 节点卡三环与进度条采用对应粉彩色，数据行虚线分隔，状态胶囊为绿色软胶囊
- 详情页四环、侧栏服务器列表、图表卡与 404/加载页共用黏土材质

## 交付内容

- `komari-theme-Clay-v1.0.0.zip`：主题安装包（根目录 `komari-theme.json` + `dist/`）
- `Clay-v1.0.0-screenshots-20261218.zip`：验收截图包
- 本说明：`Clay-v1.0.0-delivery-20261218.md`
- 截图：Clay-desktop-1600x1000.png、Clay-mobile-full.png、Clay-detail-full.png、Clay-table.png、Clay-404.png、Clay-compare-reference.png
- 对比度证据：`docs/contrast-evidence-v1.0.0-20261218.json`（0 违规 / 10 次全页扫描，最低通过对比度 5.07:1（clay-ring-sublabel）；扫描视口 1600×1000，语言 zh-CN）

## 验收覆盖

- 桌面 1600×1000 首屏、移动 390 宽全页、详情页全页（含图表）、表格视图、404 页面
- 参考图同屏对比（左参考图 / 右主题桌面截图）
- 功能：统一数据层、离线降饱和与最后上报、中文图表标题、UUID 短显、搜索/分组/视图切换、移动单列、`prefers-reduced-motion` 关闭动效
- 后台 managed 设置：品牌标题、默认外观、默认视图、主要内容宽度、卡片 IP 标签、详情侧栏服务器列表、离线节点位置、自定义页脚

## 验证结果

- `npm run test:clay`：7 组通过
- `npm run build`：通过
- 对比度：10 次全页扫描 0 违规；0 违规 / 10 次全页扫描，最低通过对比度 5.07:1（clay-ring-sublabel）

## 切换方式

1. 解压主题包到 `/data/apps/komari/data/theme/Clay/`（目录内直接为 `komari-theme.json` 与 `dist/`）。
2. 在 Komari 后台选择主题 **Clay**；或执行：

```bash
sqlite3 /data/apps/komari/data/komari.db "UPDATE configs SET value='\"Clay\"' WHERE key='theme';"
docker restart komari-komari-1
```

3. 访问 `http://127.0.0.1:25774/api/public` 核对 `theme` 字段；切回默认主题（SoftUI / NekoVPS 等）仅修改主题配置，不涉及数据迁移。

## 兼容性与约束

- 不改后端接口、不改数据库结构；仅提供前端主题资源
- 节点数据来自统一 `/api/nodes` 与实时推送；离线节点使用现有数据降饱和显示并展示最后上报时间
- Node 版本：Vite 构建使用本机 Node 22 / 项目现有依赖
