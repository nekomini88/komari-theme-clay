# Komari Clay

奶油底 + 粉彩蓬松卡 + 黏土内外柔影的 Komari Monitor 主题。

## 设计要点

- 背景：奶油底 `#FFF6EC`
- 粉彩卡：桃 `#FFD6C2` / 薄荷 `#C8EAD3` / 天蓝 `#C7E3F5` / 鹅黄 `#FFE9A8`
- 文字：深梅 `#3D2B3F`，次级 `#6C5568`，弱化 `#685463`
- 强调：黏土紫 `#6D4FC4`（按钮渐变 `#7456CF → #5B3FB5`）
- 环形仪表：桃橙 / 薄荷绿 / 天蓝 / 鹅黄，粗圆头描边

- 大圆角卡片（30px）配内阴影高光与外柔影，顶部导航、状态条、搜索框、分段控件均为黏土胶囊
- KPI 四卡分别使用桃/薄荷/天蓝/鹅黄粉彩底，环轨为白色半透明粗环
- 节点卡三环与进度条采用对应粉彩色，数据行虚线分隔，状态胶囊为绿色软胶囊
- 详情页四环、侧栏服务器列表、图表卡与 404/加载页共用黏土材质

## 功能

- 统一数据层：节点卡包含 CPU、内存、磁盘、流量、在线状态、价格/到期信息；离线节点降饱和并显示最后上报时间
- 支持搜索、分组、卡片/表格视图切换；图表标题、工具栏、图例随界面语言本地化（简体中文/繁體中文/English/日本語/Bahasa Indonesia）
- UUID 短显、流量配额按 `traffic_limit_type` 聚合、访客设置 8 项后台主题项（标题/默认外观/默认视图/内容宽度/IP 标签/详情侧栏/离线排序/自定义页脚）
- 移动端状态条与节点列表单列排布，桌面自动多列；`prefers-reduced-motion` 下关闭过渡动效
- 页面图标使用 Nekomini 品牌 favicon / apple-touch-icon / PWA 图标
- 桌面/移动/详情/404/表格全页截图与参考图同屏对比见交付包

## 安装与切换

1. 将 `komari-theme-Clay-v1.0.0.zip` 解压到 Komari 的 `data/theme/Clay/`，使该目录包含 `komari-theme.json` 与 `dist/`。
2. 在 Komari 后台的主题设置中选择 **Clay** 并保存；重启 `komari-komari-1` 容器后以 `/api/public` 的 `theme` 字段确认。
3. 切换其他主题只需在后台选择对应主题；主题只替换前端资源与主题设置，不修改节点数据，切回默认主题只需要变更主题选项。

SQL 方式（等价）：

```bash
sqlite3 /data/apps/komari/data/komari.db "UPDATE configs SET value='\"Clay\"' WHERE key='theme';"
docker restart komari-komari-1
```

## 构建与测试

```bash
npm install
npm run test:clay
npm run build
```

- 数据聚合单元测试：7 组通过
- 主题构建：Vite 生产构建通过
- 对比度证据：`docs/contrast-evidence-v1.0.0-20261218.json`（0 违规 / 10 次全页扫描，最低通过对比度 5.07:1（clay-ring-sublabel））

## 源码导览

- `src/clay-tokens.css`：主题色板令牌
- `src/clay.css`：主题样式与响应式规则
- `src/components/ClayUI.tsx`：环形仪表与 KPI 组件
- `src/components/ClayThemeBridge.tsx`：后台默认外观应用
- `src/utils/clayMetrics.ts`：KPI/流量配额聚合
- `komari-theme.json`：主题元数据与 8 项 managed 设置
- `scripts/contrast-probe.js`：对比度扫描探针
- `docs/交付说明-Clay-v1.0.0.md`：交付说明
- `docs/contrast-evidence-v1.0.0-20261218.json`：对比度证据

## 作者

Nekomini · https://github.com/nekomini88/komari-theme-clay
