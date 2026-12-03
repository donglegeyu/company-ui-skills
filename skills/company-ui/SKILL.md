---
name: "company-ui-for-agents"
description: "AI Agent 消费 @donglegeyu/company-ui 组件库的总入口。强制 AI 使用 CompanyXxx 组件（而非 antd 原生）、遵循品牌令牌 #F95914、遵守类型安全和样式规范。在任何使用 company-ui 的项目中生成 React 代码时必须加载。"
---

<!-- company-ui-for-agents skill
     version: 1.14.0
     updated: 2026-12-03
     source: https://raw.githubusercontent.com/donglegeyu/company-ui-skills/main/skills/company-ui/SKILL.md
     remote-version: https://raw.githubusercontent.com/donglegeyu/company-ui-skills/main/skills/company-ui/VERSION
-->

# Company UI for Agents

> **Skill 版本**：`1.14.0`（快照式安装，不随源仓库自动更新——见下方「〇、版本自检」）
>
> **版本基准**：`@donglegeyu/company-ui@1.2.47`（AdminLayoutTemplate 自 1.2.36 起提供；内置默认 Logo 自 1.2.39 起提供；`DrawerFormTemplate`/`DrawerDetailTemplate`/`AiActionGuard` 自 1.2.44 起提供；`CompanyChart` 图表组件族自 1.2.47 起提供；`ApprovalActionBar` 审批操作栏族自 2.18.0 起提供；`AttachmentUpload` / `EditableDetailList` 自 3.0.0 起提供。**3.0.0 破坏性变更**：运行时 CSS 变量前缀 `--ant-*` → `--cy-*`（GlobalTheme `cssVar: { prefix: "cy" }`，色值与 DOM 类名 `.ant-*` 零变化；业务侧直接读 `--ant-*` 变量的需迁移为 `var(--cy-xxx, <antd 官方值兜底>)`）），基于 Ant Design 6.x，品牌主色 `#F95914`。
>
> 本 Skill 是 AI Agent 消费组件库的「驾照」——确保生成的代码合规、可运行、品牌一致。

## 〇、版本自检（每次会话首次使用本 Skill 时执行一次）

本 Skill 采用**快照式安装**（复制到本机 skills 目录后不随源仓库自动更新）。为防止「规范源已升级、本机快照停在旧版」的规范演进漂移，**每次会话首次使用本 Skill 时先做一次版本自检**——一次 curl（≤3 秒超时），失败静默跳过、不阻塞任务：

1. 读取本文件头部注释的 `version:`（即本机安装版本，已随文件加载进上下文，无需重读文件）
2. 拉取远端最新版本：`curl -fsSL --max-time 3 https://raw.githubusercontent.com/donglegeyu/company-ui-skills/main/skills/company-ui/VERSION`
3. **远端更新** → 向用户输出一句升级提示（命令见下），然后**按本文件内容继续当前任务**（旧版规则仍远好于没有规则）
4. **版本一致或网络失败** → 静默继续，不输出任何内容

升级命令（整文件覆盖为最新版，新会话生效）：

```bash
curl -fsSL -o ~/.trae-cn/skills/company-ui-for-agents/SKILL.md \
  https://raw.githubusercontent.com/donglegeyu/company-ui-skills/main/skills/company-ui/SKILL.md
```

> **给维护者**：任何 SKILL.md 内容变更，必须（1）同步 bump 头部 `version:` 注释与「Skill 版本」引用行，（2）同步更新仓库根的 `VERSION` 文件（两者数值一致），（3）在尾部「版本历史」追加一行，（4）保持本地 `.trae/skills/` 与 GitHub 双源同步。

### 包版本自检（仅业务项目，company-ui 仓库自身不跑）

上面的 Skill 版本自检只能发现「规范快照落后」，发现不了业务项目里**安装的包本身落后**。每次会话首次使用本 Skill 时，与 Skill 版本自检**同批**执行一次包版本自检，三处比对：

| 来源 | 读取方式 |
|---|---|
| 项目声明 | 业务项目 `package.json` 的 `dependencies` / `devDependencies` 中 `@donglegeyu/company-ui` 的 semver |
| 实际安装 | `node_modules/@donglegeyu/company-ui/package.json` 的 `version` |
| registry 最新 | `npm view @donglegeyu/company-ui version --fetch-timeout=3000 --fetch-retries=0`（超时保护，失败静默跳过） |

判定与动作：

1. **实际安装低于 registry latest**，或**实际安装不满足项目声明的 semver** → 向用户输出一句升级提示 + 升级命令，然后**继续当前任务**（不阻塞）
2. **三者一致**（实际安装满足声明范围且等于 latest）→ 静默，不输出
3. **读不到 `node_modules`**（未安装 / 非业务项目）或 `npm view` 网络失败 → 静默跳过，不阻塞任务

升级命令（执行后需**重启 dev server** 才生效）：

```bash
npm i @donglegeyu/company-ui@latest
```

约束：

- 这条自检**只针对业务项目**；在 `company-ui` 仓库自身开发组件库时不需要跑（仓库自身的版本由发布流程管理）
- 自检**只输出终端提示**，禁止把版本号常量写进生成的业务代码（如 `const COMPANY_UI_VERSION = '1.2.47'`）

## 何时调用

- 用户项目已安装 `@donglegeyu/company-ui`，需要生成 React/TypeScript 代码
- 用户提到 CompanyButton / CompanyTable / CompanySelect / SmartListTemplate 等组件名
- 用户要求生成后台管理页面、列表页、表单页、详情页
- 用户要求使用公司组件库、企业 UI 规范
- 任何涉及 antd 组件的代码生成场景（应自动替换为 CompanyXxx）

***

## 〇.五、列表页工具栏按钮位置速查（写代码前先对号入座，一次命中）

两个模板家族的工具栏 API **完全不同，禁止互相套用**。按钮位置按下表，**禁止凭感觉挑槽**：

| 模板 | 新增/导出/批量等主业务按钮 | 次级工具（状态切换 Radio 等） | 帮助入口 |
|---|---|---|---|
| `SmartListTemplate` | `toolbarActions`（工具栏左侧，与内置「列设置/密度/刷新」同组） | `toolbarRightActions`（工具栏右侧，默认不传，只放轻控件） | `titleActions` |
| `StatisticsListPage` / `TreeTableTemplate` | **`toolbarLeftExtra`（与内置「列设置/密度/刷新」同组，渲染在其左侧）** | `toolbarRightExtra`（业务按钮与内置图标之间，默认不传，只放轻控件） | `titleActions` |

- **新增按钮在 `StatisticsListPage` / `TreeTableTemplate` 里放 `toolbarLeftExtra`**——与内置「列设置/密度/刷新」同组紧挨（搜索框/筛选仍在工具栏最左）
- `StatisticsListPage` / `TreeTableTemplate` **没有** `toolbarActions` / `toolbarRightActions`，传了不渲染
- `titleActions` 全家族只放「快速上手」帮助入口，禁放业务按钮（详见「列表页按钮布局纪律」）
- `TreeTableTemplate` 右表为内置 ListPage（复制自 `StatisticsListPage` 独立演进），工具栏 props 与 `StatisticsListPage` 同构（`toolbarLeftExtra` / `toolbarRightExtra` 同名同位）

***

## 一、八条红线（违反即不合格）

### 1. 禁止使用 antd 原生组件

```tsx
// ❌ 错误
import { Button, Input, Select } from 'antd';

// ✅ 正确
import { CompanyButton, CompanyInput, CompanySelect } from '@donglegeyu/company-ui';
```

**白名单**（antd 原生组件库未封装，可直接用）：`Space`、`Tag`、`Form`、`Row`、`Col`、`Popover`、`Menu`、`App`、`theme`（仅用于 `useToken`）、`ConfigProvider`（仅用于局部覆盖）。

### 2. 禁止硬编码颜色

```tsx
// ❌ 错误
<div style={{ color: '#F95914' }}>品牌色文字</div>

// ✅ 正确（运行时消费 token）
import { theme } from 'antd';
const { token } = theme.useToken();
<div style={{ color: token.colorPrimary }}>品牌色文字</div>

// ✅ 也可用 designRules 常量
import { designRules } from '@donglegeyu/company-ui';
<div style={{ color: designRules.colors.brand }}>品牌色文字</div>
```

> **3.0.0 破坏性变更**：运行时 CSS 变量前缀已从 `--ant-*` 改为 `--cy-*`（`cssVar: { prefix: "cy" }`，色值与 DOM 类名 `.ant-*` 零变化）。业务侧样式直接读 CSS 变量时一律用 `var(--cy-xxx, <antd 官方值兜底>)`（如 `var(--cy-gold-6, #faad14)`）——变量优先、官方值兜底，禁止硬编码色值。

### 3. 禁止使用 `!important`

```tsx
// ❌ 错误
<div className="my-style" /> // CSS: .my-style { color: red !important; }

// ✅ 正确：用 ConfigProvider 组件级覆盖
<ConfigProvider theme={{ components: { Button: { defaultColor: '#ff4d4f' } } }}>
  <CompanyButton>红色文字按钮</CompanyButton>
</ConfigProvider>

// ✅ 正确：用内联 style（权重天然高于 class）
<CompanyButton style={{ marginRight: 8 }}>间距按钮</CompanyButton>
```

### 4. 禁止使用 `any` 类型

```tsx
// ❌ 错误
function handleData(data: any) { ... }

// ✅ 正确
interface UserData {
  id: number;
  name: string;
  status: 'active' | 'inactive';
}
function handleData(data: UserData) { ... }
```

### 5. 禁止默认导出

```tsx
// ❌ 错误
export default function MyComponent() { ... }

// ✅ 正确
export function MyComponent() { ... }
// 或
export const MyComponent = () => { ... };
```

### 6. 业务模板组件优先于基础组件

AI 在生成页面时，必须优先使用业务模板组件，仅在业务模板无法满足时才退回到共享组件，最后才用基础组件手动拼装。

```tsx
// ❌ 错误：用基础组件手动拼列表页
import { CompanyTable, CompanyPagination, CompanyButton } from '@donglegeyu/company-ui';
<CompanyTable columns={cols} dataSource={data} />
<CompanyPagination total={total} />

// ✅ 正确：用业务模板组件一步到位
import { SmartListTemplate } from '@donglegeyu/company-ui';
<SmartListTemplate title="用户列表" fields={fields} dataSource={dataSource} />
```

| 优先级 | 组件层 | 示例 | 何时使用 |
|---|---|---|---|
| 1（最高） | 业务模板 | `AdminLayoutTemplate` / `SmartListTemplate` / `FormPageTemplate` / `DetailPageTemplate` / `StatisticsListPage` | 后台骨架 / 标准列表页 / 表单页 / 详情页 / 统计页 |
| 2 | 共享组件 | `ActionCell` / `BaseInfoForm` / `PageTitle` / `PageTitleActions` / `SectionTitle` | 业务模板不覆盖的局部场景 |
| 3（最低） | 基础组件 | `CompanyTable` / `CompanyForm` / `CompanyButton` | 基础组件无法满足时的手动拼装 |

### 7. 图标一律使用内置图标键（禁止 antd 图标进菜单）

`AdminLayoutTemplate` / `CompanySidebar` 等含图标组件的菜单项**一律用 `icon` 字符串键**（如 `icon: 'setting'`），键名以组件库内置图标集为准（完整清单见「页面骨架规则」的图标清单，也可查文档站 `/icon-library` 精选集）。**禁止**把 `@ant-design/icons` 组件（如 `<SettingOutlined />`）传给 `iconNode`——antd 图标为填充风格、尺寸体系不同，与本库线性图标混用会导致视觉不一致（源码渲染优先级 `iconNode || icon`，传了会**完全遮蔽**库图标系统）。

```tsx
// ❌ 错误：iconNode 塞 antd 图标，遮蔽内置图标集
import { SettingOutlined } from '@ant-design/icons';
{ key: 'system', label: '系统设置', iconNode: <SettingOutlined /> }

// ✅ 正确：icon 字符串键（内置图标集已覆盖常见业务菜单）
{ key: 'system', label: '系统设置', icon: 'setting' }

// ✅ 更简：业务菜单可不写 icon，组件按菜单名关键词自动匹配
{ key: 'finance', label: '财务管理', children: [...] }  // → 自动匹配 wallet
```

**常用业务图标键**：`home` `setting` `commodity` `buy` `order` `file-cabinet` `box` `wallet` `table` `comments` `people-top-card` `tag` `category-management` `all-application` `folder-open`。
`iconNode` 仅在内置图标集**确实没有**所需图标时使用（传了即优先生效、不再使用内置图标集）。`icon` 传内置精选集之外的值（如 Sprite symbol id `id-card-v-klbe0a04`，与 `IconSelect` 图标池一致）会**原样透传**，渲染层按 Sprite symbol 渲染（需业务侧已加载对应 sprite，否则空白；开发环境每个未知值只警告一次）。

### 8. 模板组件配套 UI 必须照抄官方示例，禁止自创

使用模板组件（`StatisticsListPage` / `SmartListTemplate` 等）的扩展点（`titleExtra` / `titleActions` / `actionColumn` / `toolbarRightExtra` 等）时：

1. **必须先查 `docs/` 下对应组件文档的「代码演示」**，原样复用示例中的组件组合（`docs/template-components/*.md` 优先，其次 `docs/antd-components/**`）。
2. **禁止**用 antd 原生组件（`DatePicker` / `Button` / `Dropdown`）或手写 DOM 结构替代官方示例形态——会丢主题 Token、丢 `slp-*` 样式联动与交互细节。
3. 必查的两个典型组合：
   - **月份选择器**：`CompanyDropdown` 包裹 + `<CompanyButton type="text" className="slp-month-trigger">` + `<CompanyDatePicker picker="month" />`（见 `docs/template-components/statistics-list-page.md` 的「统计卡片 + 月份选择器」演示）。`slp-month-trigger` 是组件内置样式钩子，负责按钮高度/内边距与面板联动。
   - **操作列**：必须用 `ActionCell`（`{ key, label, onClick, danger?, confirm? }` + `bodyCell` 渲染），禁止手拼 `<Space>` + 多个 `CompanyButton`。
4. 文档里没有现成示例时，先找**最接近的同类示例**照抄结构，再替换字段；不得凭空发明新的 DOM 层级。
5. **用户用 `demo-xxx` slug 指代某个 demo 效果时**：在 `docs/template-components/*.md` 中 grep `{#demo-xxx}` 定位对应组件文档的「代码演示」小节（demo 标题形如 `### 标题 {#demo-xxx}`），**原样复用**该实现；文档站上每个 demo 标题旁的品牌色 chip 点击即复制 slug 本体。
   - **能力型 demo slug 必须全局唯一**：格式 `demo-<组件kebab名>-<能力>`（组件 kebab 名 = 文档文件名去 `.md`，如 `smart-list-template`），首个 demo 统一命名 `demo-<组件kebab名>-basic`（如 `demo-smart-list-template-basic`），禁止裸用 `demo-basic`。
   - **API/类型章节锚点**沿用 `demo-<类型名kebab>`（类型名全局唯一，如 `demo-view-switcher-props`）。
   - **下指令示例**：给 AI 写「参考 statistics-list-page 的 demo-statistics-list-page-view-switch」即可唯一定位该 demo。

```tsx
// 以下是 dumi 文档 demo 形态的完整示例（业务代码中请改为具名导出，见红线 5）
import React, { useState } from 'react';
import { DownOutlined } from '@ant-design/icons';
import {
  ActionCell,
  CompanyButton,
  CompanyDatePicker,
  CompanyDropdown,
  CompanyMessage,
  StatisticsListPage,
} from '@donglegeyu/company-ui';
import type { Dayjs } from 'dayjs';
import type {
  PageResponse,
  StatisticCardConfig,
  StatisticsColumn,
  StatisticsFilterField,
} from '@donglegeyu/company-ui';

type RecordItem = {
  id: number;
  code: string;
};

const fetchData = async (params: Record<string, unknown>): Promise<PageResponse<RecordItem>> => ({
  list: [{ id: 1, code: 'A001' }],
  total: 1,
  pageNum: (params.pageNum as number) || 1,
  pageSize: (params.pageSize as number) || 10,
});

const columns: StatisticsColumn<RecordItem>[] = [
  { key: 'code', label: '编号', visible: true, width: 160 },
];

const filterFields: StatisticsFilterField[] = [
  { key: 'code', label: '编号', type: 'input', placeholder: '请输入编号' },
];

const statisticCards: StatisticCardConfig[] = [{ key: 'total', title: '总数', value: '1' }];

// 月份选择器：照抄官方示例（CompanyDropdown + type="text" 按钮 + slp-month-trigger 类）
const MonthSelector = () => {
  const [open, setOpen] = useState(false);
  const [month, setMonth] = useState('2026 年 4 月');

  const handleChange = (date: Dayjs | null) => {
    if (!date) return;
    const label = `${date.year()} 年 ${date.month() + 1} 月`;
    setMonth(label);
    setOpen(false);
    CompanyMessage.info(`已切换到 ${label}`);
  };

  return (
    <CompanyDropdown
      open={open}
      onOpenChange={setOpen}
      trigger={['click']}
      popupRender={() => (
        <div className="slp-month-panel" onClick={(e) => e.stopPropagation()}>
          <CompanyDatePicker
            picker="month"
            open={open}
            onChange={handleChange}
            onOpenChange={(o) => {
              if (!o) setOpen(false);
            }}
            inputReadOnly
          />
        </div>
      )}
    >
      <CompanyButton type="text" className="slp-month-trigger" onClick={() => setOpen(!open)}>
        <span style={{ marginRight: 4 }}>{month}</span>
        <DownOutlined
          style={{
            fontSize: 12,
            transition: 'transform 0.2s',
            transform: open ? 'rotate(180deg)' : 'rotate(0deg)',
          }}
        />
      </CompanyButton>
    </CompanyDropdown>
  );
};

export default function CheckListPage() {
  return (
    <div style={{ height: 560 }}>
      <StatisticsListPage<RecordItem>
        title="安检结果查询"
        titleExtra={<MonthSelector />}
        statisticCards={statisticCards}
        filterFields={filterFields}
        columns={columns}
        // 操作列必须用 ActionCell，禁止手拼按钮
        actionColumn={{
          title: '操作',
          width: 180,
          render: (record) => (
            <ActionCell
              buttons={[
                {
                  key: 'detail',
                  label: '详情',
                  onClick: () => CompanyMessage.info(`详情 ${record.code}`),
                },
                {
                  key: 'delete',
                  label: '删除',
                  confirm: true,
                  confirmTitle: `确定删除 ${record.code} 吗？`,
                  onClick: () => CompanyMessage.warning(`已删除 ${record.code}`),
                },
              ]}
            />
          ),
        }}
        fetchData={fetchData}
        defaultPageSize={10}
      />
    </div>
  );
}
```

反例（自创结构，禁止）：

```text
// ❌ 裸 DatePicker + 普通按钮，绕开官方示例
<CompanyDatePicker picker="month" open={open} onChange={handleChange} />
<CompanyButton onClick={() => setOpen(!open)}>2026 年 4 月</CompanyButton>

为什么不行：
1. 少了 CompanyDropdown 包裹 → 面板不跟随触发器定位，点外部不关闭
2. 按钮缺 type="text" + slp-month-trigger → 拿不到 StatisticsListPage 内置的 .slp-month-trigger 样式（高度、内边距、图标旋转联动全部失效）
3. 裸 DatePicker 常驻渲染会撑高标题区，与官方示例的弹层形态不一致
```

***

## 二、安装与初始化

### 安装

```bash
npm install @donglegeyu/company-ui
# peer deps（如未安装）
npm install antd@^6.0.0 @ant-design/icons@^5.0.0 react@^19.0.0 react-dom@^19.0.0
```

### 入口包裹

```tsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import { ThemeProvider } from '@donglegeyu/company-ui';
import App from './App';

const root = createRoot(document.getElementById('root')!);
root.render(
  <React.StrictMode>
    <ThemeProvider>
      <App />
    </ThemeProvider>
  </React.StrictMode>
);
```

`ThemeProvider` 内部用 `ConfigProvider theme={companyTheme}` 包裹，所有 CompanyXxx 组件自动继承品牌 Token。

***

## 三、组件全清单

### 基础组件（80 个，按分组）

所有基础组件从 `@donglegeyu/company-ui` 具名导出，命名规则 `Company + 组件名`。

#### 通用 General

| 组件 | 导出名 | 用途 |
|---|---|---|
| 按钮 | `CompanyButton` | 主操作触发器，5 种 variant |
| 悬浮按钮 | `CompanyFloatButton` | 页面级悬浮操作 |
| 图标 | `CompanyIcon` | 语义化 SVG 图标 |
| 排版 | `CompanyTypography` | 标题/段落/文本/链接 |

#### 布局 Layout

| 组件 | 导出名 | 用途 |
|---|---|---|
| 分割线 | `CompanyDivider` | 区域分隔 |
| 弹性布局 | `CompanyFlex` | Flex 布局容器 |
| 栅格行 | `CompanyRow` | 栅格行 |
| 栅格列 | `CompanyCol` | 栅格列 |
| 布局 | `CompanyLayout` | 页面布局（Header/Sider/Content/Footer） |
| 瀑布流 | `CompanyMasonry` | 瀑布流网格 |
| 间距 | `CompanySpace` | 元素间距（垂直/水平） |
| 分隔面板 | `CompanySplitter` | 可调整大小的分割面板 |

#### 导航 Navigation

| 组件 | 导出名 | 用途 |
|---|---|---|
| 锚点 | `CompanyAnchor` | 锚点导航 |
| 面包屑 | `CompanyBreadcrumb` | 面包屑导航 |
| 下拉菜单 | `CompanyDropdown` | 下拉菜单 |
| 导航菜单 | `CompanyMenu` | 导航菜单 |
| 分页 | `CompanyPagination` | 分页导航 |
| 步骤条 | `CompanySteps` | 步骤进度 |
| 标签页 | `CompanyTabs` | Tab 切换 |

#### 数据录入 Data Entry

| 组件 | 导出名 | 用途 |
|---|---|---|
| 自动完成 | `CompanyAutoComplete` | 自动补全输入 |
| 级联选择 | `CompanyCascader` | 级联选择 |
| 多选框 | `CompanyCheckbox` | 多选 |
| 颜色选择器 | `CompanyColorPicker` | 颜色选择 |
| 日期选择框 | `CompanyDatePicker` | 日期选择 |
| 表单 | `CompanyForm` | 表单容器（含校验） |
| 输入框 | `CompanyInput` | 文本输入 |
| 数字输入框 | `CompanyInputNumber` | 数字输入 |
| 提及 | `CompanyMentions` | @ 提及 |
| 单选框 | `CompanyRadio` | 单选 |
| 评分 | `CompanyRate` | 星级评分 |
| 选择器 | `CompanySelect` | 下拉选择 |
| 滑动输入条 | `CompanySlider` | 滑块输入 |
| 开关 | `CompanySwitch` | 开关切换 |
| 时间选择框 | `CompanyTimePicker` | 时间选择 |
| 穿梭框 | `CompanyTransfer` | 穿梭框 |
| 树选择 | `CompanyTreeSelect` | 树形选择 |
| 上传 | `CompanyUpload` | 文件上传 |

#### 数据展示 Data Display

| 组件 | 导出名 | 用途 |
|---|---|---|
| 头像 | `CompanyAvatar` | 用户头像 |
| 徽标数 | `CompanyBadge` | 计数徽标 |
| 日历 | `CompanyCalendar` | 日历 |
| 卡片 | `CompanyCard` | 内容卡片 |
| 走马灯 | `CompanyCarousel` | 轮播 |
| 折叠面板 | `CompanyCollapse` | 折叠面板 |
| 描述列表 | `CompanyDescriptions` | 键值对描述 |
| 空状态 | `CompanyEmpty` | 空状态占位 |
| 图片 | `CompanyImage` | 图片预览 |
| 列表 | `CompanyList` | 列表展示 |
| 气泡卡片 | `CompanyPopover` | 气泡卡片 |
| 二维码 | `CompanyQRCode` | 二维码 |
| 分段控制器 | `CompanySegmented` | 分段控制 |
| 统计数值 | `CompanyStatistic` | 统计数字 |
| 表格 | `CompanyTable` | 数据表格 |
| 标签 | `CompanyTag` | 状态标签 |
| 时间轴 | `CompanyTimeline` | 时间轴 |
| 文字提示 | `CompanyTooltip` | Tooltip |
| 漫游式引导 | `CompanyTour` | 引导教程 |
| 树形控件 | `CompanyTree` | 树形控件 |

#### 图表 Charts

| 组件 | 导出名 | 用途 |
|---|---|---|
| 图表 | `CompanyChart` | 通用图表（AntV G2 5.x spec 直传，开箱即用） |
| 折线图 | `CompanyLineChart` | 预设折线图 |
| 面积图 | `CompanyAreaChart` | 预设面积图 |
| 柱形图 | `CompanyBarChart` | 预设柱形图 |
| 分组柱形图 | `CompanyGroupedBarChart` | 预设分组柱形图 |
| 堆叠柱形图 | `CompanyStackedBarChart` | 预设堆叠柱形图 |
| 饼图 | `CompanyPieChart` | 预设饼图 |
| 环形图 | `CompanyDonutChart` | 预设环形图 |

> 图表族内置品牌色板（`CHART_COLOR_10`/`CHART_COLOR_20`）与 `companyChartTheme`，默认注入品牌主题，禁止在业务代码里硬编码图表配色；优先用预设组件，只有预设覆盖不了的自定义图形才用 `CompanyChart` 直传 G2 spec。

#### 反馈 Feedback

| 组件 | 导出名 | 用途 |
|---|---|---|
| 警告提示 | `CompanyAlert` | 警告条 |
| 抽屉 | `CompanyDrawer` | 侧边抽屉 |
| 全局提示 | `CompanyMessage` | 全局 Toast |
| 对话框 | `CompanyModal` | 模态框 |
| 通知提醒框 | `CompanyNotification` | 通知 |
| 气泡确认框 | `CompanyPopconfirm` | 确认气泡 |
| 进度条 | `CompanyProgress` | 进度条 |
| 结果 | `CompanyResult` | 结果页 |
| 骨架屏 | `CompanySkeleton` | 骨架屏 |
| 加载中 | `CompanySpin` | 加载旋转 |
| 水印 | `CompanyWatermark` | 水印 |

#### 其他 Other

| 组件 | 导出名 | 用途 |
|---|---|---|
| 固钉 | `CompanyAffix` | 固定定位 |
| 包裹组件 | `CompanyApp` | App 上下文 |
| 边框流光 | `CompanyBorderBeam` | 动画边框 |
| 全局化配置 | `CompanyConfigProvider` | 全局配置 |

### 共享组件（18 个）

| 组件 | 导出名 | 用途 |
|---|---|---|
| 操作按钮组 | `ActionCell` | 表格操作列，超 2 个自动折叠（按钮/下拉项支持 `disabled`） |
| 附件上传 | `AttachmentUpload` | 受控附件管理（标题行 + 上传按钮 + 附件表格预览/下载），`onUpload` 由业务注入上传实现，不耦合上传接口，作为 FormPageTemplate children 嵌入 |
| 多列表单 | `BaseInfoForm` | 字段驱动的多列表单 |
| 账号切换器 | `CompanyAccountSwitcher` | 多账号切换面板（账号列表 + 当前项对勾 + 登录更多 + 移除），纯 UI 受控，登录逻辑业务侧自接 |
| 色阶 | `ColorScale` | 颜色渐变选择器 |
| 可编辑明细表 | `EditableDetailList` | 行级保存制可编辑明细表（编辑/只读双态 + 行级必填校验），ref `checkEditingRows` 供表单页保存前检查未保存编辑行，作为 FormPageTemplate children 嵌入 |
| 省略文本 | `EllipsisText` | 文本溢出 + Tooltip |
| 底部操作栏 | `FormFooterActions` | 表单底部固定操作栏（`extra` 插槽放自定义按钮组，渲染在取消/确定左侧，如嵌入 ApprovalActionBar 审批按钮组） |
| 视图切换器 | `ViewSwitcher` | 列表视图切换/保存/另存为（内置保存抽屉，SmartListTemplate、StatisticsListPage 内置） |
| 页面标题 | `PageTitle` | 标准页头 |
| 页面标题操作区 | `PageTitleActions` | 页头右侧操作区：`.Text` 描述文字（三级灰）/ `.Link` 主色链接 / 按钮混排，样式内置免手写 |
| 分组标题 | `SectionTitle` | 区块分隔标题（`titleExtra` 插槽放标题行最右侧扩展内容） |
| 无障碍检查 | `AccessibilityChecker` | 无障碍审计 |
| SVG 图标 | `SvgIcon` | SVG 图标组件 |
| 图标画廊 | `IconGallery` | 图标浏览器 |
| IconPark 画廊 | `IconParkGallery` | IconPark 图标浏览 |
| 图标探索器 | `IconExplorer` | 图标搜索 |
| IconPark Hook | `useIconPark` | IconPark 图标 Hook |

### 业务模板组件（15 个）

| 组件 | 导出名 | 用途 |
|---|---|---|
| 布局模板 | `AdminLayoutTemplate` | ⭐ 后台骨架一步到位（侧边栏+页签+内容区，页签/高亮/间距全托管） |
| 智能列表模板 | `SmartListTemplate` | 筛选+表格+分页+列设置+视图切换 |
| 统计列表页 | `StatisticsListPage` | 统计卡片+高级筛选+表格（传 `viewEndpoint` 时可挂载视图切换；`viewSwitcherPortalContainer` 可将切换器 portal 提升到外部标题栏） |
| 左树右表模板 | `TreeTableTemplate` | ⭐ 左树（搜索/虚拟根/节点「更多」下拉操作/底部新增按钮或自定义操作区 `treeAddArea`/独立滚动/节点文字省略/拖拽调宽）+ 右表（内置 ListPage，与 `StatisticsListPage` 同构，搜索行上方显示选中节点路径面包屑 `showNodeInfo` + 右侧插槽 `nodeInfoExtra`，标题栏由模板统一渲染） |
| 表单页模板 | `FormPageTemplate` | 分组多列表单+底部操作栏（独立页） |
| 抽屉表单 | `DrawerFormTemplate` | 抽屉承载新增/编辑，内置 footer 与关闭拦截（440px，遮罩禁关） |
| 抽屉详情 | `DrawerDetailTemplate` | 抽屉承载只读详情，结构化头部（name/tags/titleActions/fields）+内容区滚动+多 Tab（440px，遮罩可关，禁用 bordered 描述表格） |
| 详情页模板 | `DetailPageTemplate` | 信息卡片+标签+多 Tab |
| 审批操作栏 | `ApprovalActionBar` | 审批详情页统一操作栏（同意/驳回/转办/加签/查看流程按钮集合可配置），点击打开内置操作抽屉，回调 resolve 自动关闭复位；业务侧只注入回调与人员/节点选项，组件不发请求不耦合业务 |
| 侧边导航 | `CompanySidebar` | 左侧双层导航 |
| 多页签栏 | `CompanyMultiTabs` | 浏览器式页签栏 |
| 筛选表单 | `FilterForm` | 独立筛选表单 |
| 列设置面板 | `ColumnSettingsPanel` | 列可见性/顺序设置 |
| 图标选择器 | `IconSelect` | 图标选择器 |
| 动作执行闸门 | `AiActionGuard` | ⭐ AI 动作白名单（allow / confirm / deny + 实时权限 + 幂等 + 审计），AI 发起的动作必须经此执行 |

### AI 动作执行闸门（AiActionGuard）

**硬规则：AI 发起的任何动作必须经过 `AiActionGuard`，禁止在业务代码里绕过闸门直接执行**（例如把模型返回的 action 直接 `fetch` / 调用业务接口）。`AiAssistantDock` 可通过 `actionGuard` 属性一次性给整块画布接线（关闭态同样生效）。

```tsx
import { AiActionGuard, CompanyButton, useAiAction } from '@donglegeyu/company-ui';
import type { AiActionAuditEvent, AiActionParams, AiActionType } from '@donglegeyu/company-ui';

// 宿主实现：每次执行前实时校验权限，禁止缓存结果
const checkPermission = (action: AiActionType, params: AiActionParams) => true;
// 宿主实现：审计落点（userId / sessionId 由闸门注入事件）
const reportAudit = (event: AiActionAuditEvent) => { /* 上报审计服务 */ };

export function AiCanvas() {
  return (
    <AiActionGuard
      domain="goods"                 // 必须由服务端/宿主注入，禁止取自 URL 或用户输入
      userId="u-1001"                // 宿主传入，组件不推断
      checkPermission={checkPermission} // 每次执行前实时调用，禁止缓存结果
      onAudit={reportAudit}          // 每个 run / undo 结束后回调
    >
      <CanvasBody />
    </AiActionGuard>
  );
}

function CanvasBody() {
  const { run } = useAiAction();
  const handleExport = async () => {
    const result = await run('export', { scope: 'filtered' }, () => ({ data: 'ok' }));
    if (!result.ok) return; // denied / forbidden / cancelled / error
    // 只有 ok 才继续后续 UI 反馈
  };
  return <CompanyButton onClick={handleExport}>导出</CompanyButton>;
}
```

- 默认策略：`allow` = navigate / open-record / prefill-filter / backfill / rollback / validate / query / create-draft / explain / close-tab / undo；`confirm` = 同会话第 2 次及以上的 navigate、export、attachment-download、声明未保存修改的 rollback；`deny` = submit / publish / delete / bulk-update / approve。
- 未知动作一律 `deny`，不存在「未禁止即可执行」。
- 写类动作（submit / publish / delete / bulk-update / approve / 落库的 create-draft）必须带 `idempotencyKey`，同一键只执行一次；超时不得自动重试。
- 失败分支返回 `{ ok: false, reason }`，不抛异常打断页面；`checkPermission` 抛错按拒绝处理并记 error 审计。

***

## 四、令牌使用规范

### 品牌关键 Token 速查

| Token | 值 | 用途 |
|---|---|---|
| `colorPrimary` | `#F95914` | 主色（按钮/链接/选中态） |
| `colorPrimaryHover` | `#E04E0E` | 主色悬停 |
| `colorPrimaryBg` | `#FFF1E6` | 选中行浅色背景 |
| `colorSuccess` | `#52C41A` | 成功 |
| `colorWarning` | `#FAAD14` | 警告 |
| `colorError` | `#FF4D4F` | 错误 |
| `colorBgContainerDisabled` | `#f5f5f5` | 禁用背景（纯灰） |
| `borderRadius` | `6` | 圆角 |
| `controlHeight` | `32` | 控件高度 |
| `fontSize` | `14` | 字号 |

### 运行时读取 Token

```tsx
import { theme } from 'antd';

function MyComponent() {
  const { token } = theme.useToken();

  return (
    <div style={{
      color: token.colorPrimary,
      padding: token.spacing,        // 8
      borderRadius: token.borderRadius, // 6
      fontSize: token.fontSize,      // 14
    }}>
      品牌色文字
    </div>
  );
}
```

### 静态读取常量

```tsx
import { designRules } from '@donglegeyu/company-ui';

designRules.colors.brand        // '#F95914'
designRules.colors.brandLight   // '#FFF1E6'
designRules.borderRadius.base   // 8
designRules.size.height.base    // 36
designRules.size.spacing.base   // 8
designRules.shadows.small       // '0 2px 8px rgba(0,0,0,0.08)'
```

***

## 五、业务模板数据契约

### PageResponse（标准分页响应）

```ts
interface PageResponse<T> {
  list: T[];       // 注意：是 list，不是 records 或 dataList
  total: number;
  pageNum: number;  // 注意：是 pageNum，不是 current！
  pageSize: number;
}
```

⚠️ **双命名陷阱**：antd 的 `pagination` prop 用 `current`（`pagination={{ current: 1 }}` 是对的），但**数据契约 `PageResponse` 用 `pageNum`**——接口返回值/mock 数据里写 `current` 会导致分页失效。两套命名并存，别混。

### FieldDefinition（SmartListTemplate 字段定义）

```ts
interface FieldDefinition {
  key: string;
  label: string;
  type?: 'input' | 'select' | 'date' | 'daterange' | 'item';
  placeholder?: string;
  options?: { label: string; value: string | number }[];
  width?: number;
  fixed?: 'left' | 'right';
  ellipsis?: boolean;
  hideInFilter?: boolean;
  sortable?: boolean;  // 可选开启（默认 false）——列头排序；业务默认不带，页面确有需要才加
}
```

- `type: 'item'` → 不出现在筛选区，仅作表格列（通常用于操作列，key 必须是 `'action'`）

- `hideInFilter: true` → 字段仍作表格列，但不进筛选区

### 插槽纪律（titleExtra / toolbarActions 等）

业务模板的扩展插槽是**固定的几个**。自定义内容只能放进这些插槽——禁止在模板外再包一层 UI，也**禁止自创用户没要的内容**：

**两层插槽模型**：底层是 `PageTitle` 本体的 2 个源码插槽（`titleExtra` = 标题右侧组、`actions` = 标题栏最右独立区），各模板在其上拆装出模板层插槽（业务实际传的 props）。`title` 是标题文字本身不是插槽；`titleSuffix` 已废弃（内部桥接到 `titleExtra`）。模板层 → 源码槽位映射：三个列表模板（`SmartListTemplate` / `StatisticsListPage` / `TreeTableTemplate`）头部插槽同构——`titleExtra` 装进 `titleExtra` 组（分割线 → 视图切换 → 自定义标签），`titleActions` → `actions`（标题栏最右）；`DetailPageTemplate` / `FormPageTemplate` 直接透传；`DrawerDetailTemplate` 抽屉头部自绘，不经过 `PageTitle`。`titleRightActions` 已废弃仅兼容保留（与 `titleActions` 同渲染进 `actions`），**标题栏最右统一只用 `titleActions`**。

| 插槽 | 语义 | 允许的内容 |
|---|---|---|
| `titleExtra` | 标题的延伸/补充（状态标签、计数） | antd `Tag` / `Space` 包 Tag——**仅当用户需求明确提到计数/状态时才传** |
| `titleActions` | 标题栏最右侧独立操作区——**只放页面级帮助入口**（「快速上手」） | 帮助入口文案 + `PageTitleActions.Text` / `PageTitleActions.Link`（样式内置）；**禁止放业务按钮**（`titleRightActions` 已废弃，全家族统一只用 `titleActions`） |
| `toolbarActions`（仅 `SmartListTemplate`） | 工具栏左侧主操作区——业务按钮 | `CompanyButton` 按钮组（主 → 次 → 危险） |
| `toolbarRightActions`（仅 `SmartListTemplate`） | 工具栏右侧轻控件区（默认不传） | 状态切换单选框等轻控件，不放业务按钮 |
| `toolbarLeftExtra`（仅 `StatisticsListPage` / `TreeTableTemplate`） | 业务按钮插槽——与内置「列设置/密度/刷新」同组，渲染在其左侧（搜索框/筛选仍在最左） | `CompanyButton` 按钮组（新增/导出等） |
| `toolbarRightExtra`（仅 `StatisticsListPage` / `TreeTableTemplate`） | 业务按钮与内置图标之间——轻控件 | 状态切换 `Radio.Group` 等轻控件，不放业务按钮 |

三条规则：
1. **禁止自创内容**：像「共 X 条 / 启用 X / 禁用 X」这类统计标签是**自定义 titleExtra，非模板内置**——用户需求里没提计数就完全不传 titleExtra（默认：不传）
2. 工具栏/操作区按钮一律 `CompanyButton` + **文字标签**（「新增」「导出」），与官方 demo 一致；**禁止**图标按钮、禁止在按钮组外加 Divider/自定义间距
3. 行内操作用 `ActionCell`（`{ key, label, onClick, danger?, confirm? }`）配 `bodyCell` 渲染——禁止每行手拼 `<Space>` + CompanyButton。**删除按钮标准：`confirm: true, confirmTitle` 二次确认；配色默认主色（`type="primary"` 或默认按钮样式），不得默认用 `danger` 危险色**（全库统一；确需红色先向用户确认）

#### 列表页按钮布局纪律（titleActions 只放帮助入口）

列表页按钮按「语义 + 容器」固定归属，**禁止凭感觉挑插槽**：

1. **`titleActions` 只放帮助类入口**（如「快速上手」），**明确禁止**放列表业务按钮：新增、导出、批量操作、删除等一律不放。
2. **列表业务按钮统一进工具栏，与内置「列设置/密度/刷新」同组紧挨**：`SmartListTemplate` 进 `toolbarActions`；`StatisticsListPage` / `TreeTableTemplate` 进 `toolbarLeftExtra`（渲染在内置图标左侧，搜索框/筛选仍在最左）。
3. **排列顺序统一为「主操作 → 次级操作 → 危险操作」**（如「新增」→「导出」→「批量删除」），同一容器内用 `<CompanySpace size={8}>` 保持 8px 间距与分组，危险操作放最右。
4. **标题栏最右统一用 `titleActions`**（全家族一致；`titleRightActions` 已废弃仅兼容保留），不要默认新开一条工具栏。标题区承载页面级入口：帮助入口文案用「快速上手」，提示文案「请查看 系统使用指南」，不承载业务动作。「描述文字 + 链接」组合直接用共享组件 `PageTitleActions`（`.Text` 三级灰 / `.Link` 主色，样式内置），不要手写 `<span>` + style。
5. **`StatisticsListPage` / `TreeTableTemplate` 的工具栏限制**：它们**没有** `toolbarActions` / `toolbarRightActions`，自定义槽只有两个：`toolbarLeftExtra`（业务按钮，与内置「列设置/密度/刷新」同组，渲染在其左侧）与 `toolbarRightExtra`（轻控件，如状态切换单选框，不放业务按钮）。其 `titleActions` 仍只放帮助入口。
6. **删除按钮默认用主色**（`type="primary"` 或默认按钮样式），**不得默认使用 `danger` 危险色**；同一容器已有主色「新增」时，删除用默认或 `type="text"` 按钮，避免两个主色按钮并排抢焦点。二次确认弹层主操作、不可恢复的批量删除等确需红色的场景，**先与用户确认**后再用。

> **自动校验闸门**：`scripts/verify-no-danger-delete.mjs` 会扫描本 Skill 示例、`docs/` 代码演示以及传入的源码目录，「删除类按钮 + `danger`」命中即失败（见「九、生成后自动校验」）——删除配色不再只是文档建议。

```tsx
// 以下是 dumi 文档 demo 形态的完整示例（业务代码中请改为具名导出，见红线 5）
import React from 'react';
import {
  CompanyButton,
  CompanySpace,
  PageTitleActions,
  SmartListTemplate,
} from '@donglegeyu/company-ui';
import type { FieldDefinition } from '@donglegeyu/company-ui';

const fields: FieldDefinition[] = [
  { key: 'name', label: '名称', type: 'input' },
  {
    key: 'status',
    label: '状态',
    type: 'select',
    options: [
      { label: '启用', value: 'enabled' },
      { label: '停用', value: 'disabled' },
    ],
  },
];

export default function UserListPage() {
  return (
    <SmartListTemplate
      title="用户列表"
      fields={fields}
      dataSource={[]}
      // 标题区只放页面级帮助入口：PageTitleActions（描述三级灰 + 主色链接，样式内置）
      titleActions={
        <PageTitleActions>
          <PageTitleActions.Text>快速上手，请查看</PageTitleActions.Text>
          <PageTitleActions.Link href="/system-guide" target="_blank">系统使用指南</PageTitleActions.Link>
        </PageTitleActions>
      }
      // 主操作 → 次级操作 → 危险操作（同一容器内，危险操作放最右），与内置「列设置/密度/刷新」同组
      toolbarActions={
        <CompanySpace size={8}>
          <CompanyButton type="primary">新增</CompanyButton>
          <CompanyButton>导出</CompanyButton>
          <CompanyButton>批量删除</CompanyButton>
        </CompanySpace>
      }
    />
  );
}
```

> 反例：`titleActions={<CompanyButton type="primary">新增</CompanyButton>}`——标题区空间窄、语义是页面级信息，塞业务按钮会与页面操作混淆，窄屏下还会挤压标题。

### ColumnField（列设置）

```ts
interface ColumnField {
  key: string;
  label: string;
  visible: boolean;
  width?: number;
  fixed?: 'left' | 'right';
}
```

### FormField（BaseInfoForm 表单字段）

```ts
interface FormField {
  name: string;
  label: string;
  type: 'input' | 'select' | 'input-number' | 'date' | 'textarea';
  required?: boolean;
  rules?: Rule[];
  options?: { label: string; value: string | number }[];
}
```

### DetailFieldItem / DetailTagItem / DetailTabItem（DetailPageTemplate）

```ts
interface DetailFieldItem { label: string; value: string; }
interface DetailTagItem { text: string; variant: 'success' | 'warning' | 'error' | 'volcano'; }
interface DetailTabItem { key: string; label: string; children: React.ReactNode; }
```

### StatisticCardConfig / StatisticsFilterField / StatisticsColumn（StatisticsListPage）

```ts
interface StatisticCardConfig { key: string; title: string; value: string | number; }
interface StatisticsFilterField {
  key: string;
  label: string;
  type: 'input' | 'select' | 'date';
  placeholder?: string;
  options?: { label: string; value: string | number }[];
}
interface StatisticsColumn {
  key: string;
  label: string;
  visible?: boolean;
  width?: number;
  render?: (record: Record<string, unknown>) => React.ReactNode;
}
```

### FormPageTemplate 速查（表单页：新建/编辑）

模板提供：页标题 + 返回箭头 + 卡片包裹内容区 + **固定底部操作栏（提交/取消）**。表单体是配置驱动：`SectionTitle` + `BaseInfoForm` + `FormField[]`。**禁止**手拼 CompanyForm 行和底部按钮栏——模板已内置。

| Props | 类型 | 说明 |
|---|---|---|
| title | string | **必传**，页面标题 |
| showBack / onBack | boolean / () => void | 标题旁返回箭头 |
| onSubmit / onCancel | () => void | 绑定到底部固定操作栏 |
| submitText / cancelText | string | 默认「提交 / 取消」 |
| submitLoading | boolean | 提交按钮 loading |
| footerPosition | 'fixed' \| 'static' | 默认 fixed |
| showFooter / footer | boolean / ReactNode | footer 传入则完全替换默认操作栏 |
| topContent | ReactNode | 内容区顶部插槽（Steps、提示条） |
| contentWrapped | boolean | 默认 true（CompanyCard 包裹）；自定义内容设 false |

最小示例：

```tsx
import { useState } from 'react';
import { FormPageTemplate, SectionTitle, BaseInfoForm } from '@donglegeyu/company-ui';
import type { FormField, FormValues } from '@donglegeyu/company-ui';

const baseFields: FormField[] = [
  { name: 'name', label: '商品名称', type: 'input', required: true },
  { name: 'category', label: '商品分类', type: 'select', options: [
    { label: '电子产品', value: 'electronics' },
    { label: '服装', value: 'clothing' },
  ]},
];

export function ProductCreatePage() {
  // onChange 第二参数 meta 标记 AI 草稿来源，纯人工表单可忽略
  const [data, setData] = useState<FormValues>({});
  return (
    <FormPageTemplate title="新增商品" showBack onSubmit={() => { /* save */ }}>
      <SectionTitle title="基础信息" />
      <BaseInfoForm value={data} fields={baseFields} onChange={setData} />
    </FormPageTemplate>
  );
}
```

分组表单：children 里重复「`<SectionTitle title="组名" />` + `<BaseInfoForm ... />`」组合即可。

### 新增/编辑/查看形态选型（Drawer vs Modal vs 独立页）

这是新增/编辑/查看承载形态的**唯一选型口径**，不要凭习惯使用 Modal。

| 场景 | 承载形态 | 组件 |
|---|---|---|
| 新增表单 | 抽屉 | `DrawerFormTemplate`（底层 `CompanyDrawer` + `BaseInfoForm`） |
| 编辑、字段少 | 抽屉 | `DrawerFormTemplate` |
| 编辑、字段多 / 多 Tab / 含子表 | 独立表单页 | `FormPageTemplate` |
| 只读查看、字段少 / 单 Tab | 抽屉 | `DrawerDetailTemplate`（440，遮罩可关，结构化头部+内容区滚动，字段用「label：value 纯文字行」） |
| 只读查看、多 Tab / 子表 / 大量字段 | 独立详情页 | `DetailPageTemplate`（整页承载，API 见「DetailPageTemplate 速查」） |
| 二次确认（删除/批量操作） | 弹窗 | `CompanyModal` |

硬性规则：

- **新增不再用 Modal**；所有新增/编辑表单默认走 `DrawerFormTemplate`。
- **同一列表的新增/编辑形态必须一致**：要么都用 Drawer，要么都走独立页，禁止同表混用 Drawer/Modal。
- **Drawer 需自建 footer**：直接用本模板，`DrawerFormTemplate` 已内置「取消 + 保存」；禁止各业务页重复手写 footer。
- **`maskClosable={false}`**：表单类抽屉默认禁止点遮罩关闭（`DrawerFormTemplate` 默认 false），避免填写中途误触丢数据；只有纯确认类 `CompanyModal` 才允许点遮罩关闭。
- **保存中拦截关闭**：`submitLoading` 为 true 时关闭图标/取消/遮罩全部拦截，避免请求未完成丢失状态。
- **宽度约定**：表单抽屉与详情抽屉统一 440px（对齐「线索推送配置详情」设计稿）；大量字段 / 多 Tab / 子表的复杂编辑转独立表单页 `FormPageTemplate`，复杂查看（多 Tab / 子表 / 大量字段）同理转独立详情页 `DetailPageTemplate`——不要把复杂详情塞进 440px 抽屉。
- **只读详情禁用描述表格**：详情字段统一「label：value 纯文字行」（头部用 `fields` prop，内容区用 label 45% 灰 + value 88% 黑文字行），禁止 `CompanyDescriptions bordered`——440px 窄抽屉下表格列宽被挤压会崩坏。
- **关闭后刷新列表**：保存成功后关闭抽屉并重新拉取/刷新列表数据。
- **禁止把 `FormPageTemplate` 塞进 Drawer**：其源码为 `position: absolute; inset: 0`，在抽屉内会定位失效。

最小示例：

```tsx
import { useState, useRef } from 'react';
import { DrawerFormTemplate, BaseInfoForm, CompanyButton, CompanySpace } from '@donglegeyu/company-ui';
import type { FormField, FormValues, BaseInfoFormRef } from '@donglegeyu/company-ui';

const fields: FormField[] = [
  { name: 'name', label: '名称', type: 'input', required: true, rules: [{ required: true, message: '请输入名称' }] },
];

export function EditDrawer() {
  const [open, setOpen] = useState(false);
  const [data, setData] = useState<FormValues>({});
  const [saving, setSaving] = useState(false);
  const formRef = useRef<BaseInfoFormRef>(null);

  const submit = async () => {
    const valid = await formRef.current?.validate();
    if (!valid) return;
    setSaving(true);
    setSaving(false);
    setOpen(false);
  };

  return (
    <CompanySpace orientation="vertical">
      <CompanyButton onClick={() => setOpen(true)}>编辑</CompanyButton>
      <DrawerFormTemplate
        open={open}
        onClose={() => setOpen(false)}
        title="编辑"
        submitLoading={saving}
        onSubmit={submit}
        maskClosable={false}
      >
        <BaseInfoForm ref={formRef} value={data} fields={fields} layout="vertical" onChange={setData} />
      </DrawerFormTemplate>
    </CompanySpace>
  );
}
```

### DrawerDetailTemplate 速查（抽屉详情：轻量只读查看）

模板提供：440px 抽屉（遮罩可关）+ 固定结构化头部（大标题 `name` + 状态标签 `tags` + 操作区 `titleActions` + 关键字段行 `fields`）+ 内容区独立滚动。字段统一「label：value 纯文字行」，**禁用 bordered 描述表格**（窄抽屉崩坏）。

| Props | 类型 | 说明 |
|---|---|---|
| open / onClose | boolean / () => void | 受控显隐（`maskClosable` 默认 `true`，与表单抽屉的 `false` 相反） |
| name | string | 头部大标题 |
| tags | ReactNode | 标题旁状态标签（`CompanyTag`） |
| titleActions | ReactNode | 右上角操作区（如「编辑」按钮） |
| fields | DrawerDetailField[] | 头部关键字段行（`{ label, value }`） |
| tabs | DrawerDetailTab[] | 多分组内容，TabBar 固定、仅页签内容滚动 |
| footer | ReactNode | 底部操作区（只读详情默认不显示） |

最小示例：

```tsx
import { useState } from 'react';
import { DrawerDetailTemplate, CompanyButton, CompanyTag } from '@donglegeyu/company-ui';
import type { DrawerDetailField } from '@donglegeyu/company-ui';

const headerFields: DrawerDetailField[] = [
  { label: '线索来源', value: '官网表单' },
  { label: '负责人', value: '张三' },
];

export function LeadDetailDrawer() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <CompanyButton type="primary" onClick={() => setOpen(true)}>查看详情</CompanyButton>
      <DrawerDetailTemplate
        open={open}
        onClose={() => setOpen(false)}
        title="详情"
        name="示例客户"
        tags={<CompanyTag color="success">已上架</CompanyTag>}
        titleActions={<CompanyButton type="primary">编辑</CompanyButton>}
        fields={headerFields}
      >
        <div style={{ display: 'flex', flexDirection: 'column', gap: 8 }}>
          <p>客户名称：示例客户</p>
          <p>意向等级：A 级</p>
        </div>
      </DrawerDetailTemplate>
    </>
  );
}
```

复杂详情（多 Tab / 子表 / 大量字段）转独立页 `DetailPageTemplate`，禁止塞进 440px 抽屉。

### DetailPageTemplate 速查（详情页：查看）

模板提供：标题栏（返回 + 头像 + 主体名称 + 标签 + 操作区）+ 信息栅格 + Tab 面板。

| Props | 类型 | 说明 |
|---|---|---|
| title | string | **必传**，页面标题 |
| showBack / onBack | boolean / () => void | 返回箭头 |
| avatar / primaryName | ReactNode | 标题旁的主体信息块 |
| tags | DetailTagItem[] | 主体名旁的状态标签 |
| infoFields | DetailFieldItem[] | 键值对信息栅格 |
| infoColumns | number | 栅格列数，如 3 |
| tabs | DetailTabItem[] | 信息区下方的 Tab 面板 |
| activeTab / onTabChange | string / (key) => void | 受控 Tab |
| titleActions | ReactNode | 解耦操作区（编辑 / 删除按钮） |

示例（覆盖全部核心 props：avatar / tags / tabs / titleActions；15 行表格完整视觉版见 llms-full.txt）：

```tsx
import { Row, Col } from 'antd';
import { DetailPageTemplate, CompanyTable, CompanyTag, CompanyButton, SectionTitle } from '@donglegeyu/company-ui';
import type { DetailFieldItem, DetailTagItem, DetailTabItem } from '@donglegeyu/company-ui';

const infoFields: DetailFieldItem[] = [
  { label: '工单编号', value: 'SC20240615001' },
  { label: '燃气编码', value: 'GAS-888234' },
  { label: '客户名称', value: '张三' },
  { label: '联系电话', value: '138****8888' },
  { label: '所属公司', value: '城南燃气分公司' },
  { label: '详细地址', value: '某某小区 12 栋 3 单元 501' },
];
const tags: DetailTagItem[] = [
  { text: '已安检', variant: 'success' },
  { text: '居民用户', variant: 'default' },
  { text: '已上传', variant: 'volcano' },
];
const tabs: DetailTabItem[] = [
  {
    key: 'detail',
    label: '详情',
    children: (
      <div style={{ padding: '0 0 16px' }}>
        <SectionTitle title="个人信息" />
        <Row gutter={[24, 16]}>
          <Col xs={24} sm={12} md={8} lg={6}>出生日期：1985-06-15</Col>
          <Col xs={24} sm={12} md={8} lg={6}>身份证号：3201**********1234</Col>
          <Col xs={24} sm={24} md={24} lg={12}>常住地址：江苏省南京市玄武区中山路100号</Col>
        </Row>
      </div>
    ),
  },
  {
    key: 'result',
    label: '安检结果',
    children: (
      <CompanyTable
        dataSource={[
          { id: 1, projectName: '燃气表检查', status: '合格' },
          { id: 2, projectName: '管道密封性', status: '合格' },
          { id: 3, projectName: '报警器检查', status: '不合格' },
        ]}
        columns={[
          { title: '检查项目', dataIndex: 'projectName' },
          { title: '状态', dataIndex: 'status', render: (text: string) => <CompanyTag>{text}</CompanyTag> },
        ]}
        pagination={false}
        rowKey="id"
      />
    ),
  },
];

export function CheckDetailPage() {
  return (
    <DetailPageTemplate
      title="安检详情"
      showBack
      avatar="张"
      primaryName="张三"
      tags={tags}
      infoFields={infoFields}
      infoColumns={3}
      tabs={tabs}
      titleActions={<CompanyButton type="primary">编辑</CompanyButton>}
    />
  );
}
```

### StatisticsListPage 速查（统计列表页：统计卡片 + 表格）

模板提供：统计卡片行 + 顶部搜索 + 高级筛选抽屉 + 表格 + 分页。

| Props | 类型 | 说明 |
|---|---|---|
| columns | StatisticsColumn[] | **必传**。列标题字段是 `label`，**antd 的 `title` 不生效** |
| fetchData | (params) => Promise<PageResponse<T>> | 严格 PageResponse 契约（`list` 不是 `records`） |
| statisticCards | StatisticCardConfig[] | 统计卡片行，不传则隐藏 |
| filterFields | StatisticsFilterField[] | 高级筛选抽屉字段 |
| searchKey | string | 顶部搜索框提交的参数名，默认 'keyword' |
| actionColumn | { width?, title?, render } | 自动追加固定右侧的操作列 |
| titleExtra | ReactNode | 紧跟标题右侧（状态标签、计数/月份选择器） |
| titleActions | ReactNode | 标题栏最右侧独立操作区——**只放帮助入口**（「快速上手」），禁放业务按钮 |
| toolbarLeftExtra | ReactNode | 业务按钮插槽——与内置「列设置/密度/刷新」同组，渲染在其左侧（搜索框/筛选仍在最左） |
| toolbarRightExtra | ReactNode | 业务按钮与内置图标之间——轻控件（如状态切换单选框），不放业务按钮 |
| viewEndpoint | string | 视图配置接口地址；传入后页面标题右侧（带分割线）显示视图切换器（与 `SmartListTemplate` 一致，含默认视图/已修改/保存/另存为） |
| onViewChange | ({ schemeId, filters }) => void | 视图切换回调，返回视图 id 与条件；组件会按条件重建筛选标签并重新请求数据 |
| onRefresh | (filterParams) => void | 传入才显示刷新按钮 |
| defaultPageSize / rowKey / size / scrollY | — | 表格行为 |

> **按钮归属**：本模板**没有** `toolbarActions` / `toolbarRightActions`。**新增/导出/批量等主业务按钮放 `toolbarLeftExtra`（与内置「列设置/密度/刷新」同组，渲染在其左侧；搜索框/筛选仍在最左）**；状态切换 `Radio.Group` 等轻控件放 `toolbarRightExtra`；`titleActions` 只放「快速上手」帮助入口（文案「快速上手」，提示「请查看 系统使用指南」）。

最小示例：

```tsx
import { StatisticsListPage } from '@donglegeyu/company-ui';
import type { StatisticsColumn, StatisticCardConfig, PageResponse } from '@donglegeyu/company-ui';

const statisticCards: StatisticCardConfig[] = [
  { key: 'total', title: '安检总数', value: 1280 },
  { key: 'passed', title: '已通过', value: 1024 },
];
const columns: StatisticsColumn<Record<string, unknown>>[] = [
  { key: 'deviceName', label: '设备名称' },
  { key: 'result', label: '安检结果' },
  { key: 'checkTime', label: '安检时间', width: 180 },
];

export function CheckResultPage() {
  return (
    <StatisticsListPage
      title="安检结果查询"
      statisticCards={statisticCards}
      columns={columns}
      searchKey="keyword"
      fetchData={async (): Promise<PageResponse<Record<string, unknown>>> =>
        ({ list: [], total: 0, pageNum: 1, pageSize: 10 })}
    />
  );
}
```

### TreeTableTemplate 速查（左树右表页：组织/分类树过滤列表）

模板提供：左树（内置搜索 + 虚拟根入口 + 节点 hover 增删改操作 + 独立滚动区域（滚动条滚动时才显示）+ 节点超长文字省略 + 拖拽调宽）+ 右侧内置 ListPage（复制自 `StatisticsListPage` 独立演进，statisticsCards / filterFields / viewEndpoint / toolbar 插槽等全部可用）。**页面标题栏由模板统一渲染**，列表白卡内搜索行上方显示当前选中节点路径面包屑。

| Props | 类型 | 说明 |
|---|---|---|
| title | ReactNode | **必传**。页面标题（模板统一渲染标题栏） |
| treeData | TreeTableNode[] | **必传**。左树扁平节点（`parent` 为空表示顶级） |
| rootNode | { key, label, icon? } | 虚拟根入口（如「全部组织」），不传不渲染 |
| onTreeSelect | (key) => void | 节点选中回调（含根节点 key）；**切换节点后业务方自行重新 fetchData** |
| onNodeAdd / onNodeEdit / onNodeDelete | (key) => void | 节点 hover「更多」下拉菜单（新增/编辑/删除）回调，不传则对应菜单项不显示 |
| onTreeAdd / treeAddText | () => void / string | 左树底部「新增」按钮回调（不传不显示；树超一屏时吸底）与按钮文案（默认「新增部门」） |
| treeAddArea | ReactNode | 左树底部自定义操作区（多按钮并排平分宽度；设置后替代 onTreeAdd 默认按钮） |
| showNodeInfo | boolean | 右侧列表搜索行上方显示选中节点路径面包屑（默认 true，按树真实层级、不含根入口层；`nodeInfoExtra` 插槽放状态标签等） |
| treeWidth / minTreeWidth / maxTreeWidth | number | 左树宽度拖拽（默认 360 / 200 / 480） |
| viewEndpoint | string | 传入后标题栏右侧显示视图切换器（与 `StatisticsListPage` 同源） |

最小示例：

```tsx
import { TreeTableTemplate } from '@donglegeyu/company-ui';
import type { TreeTableNode, StatisticsColumn, PageResponse } from '@donglegeyu/company-ui';

const treeData: TreeTableNode[] = [
  { key: 'east', label: '华东燃气公司' },
  { key: 'hangzhou', label: '杭州分公司', parent: 'east' },
];
const columns: StatisticsColumn<Record<string, unknown>>[] = [
  { key: 'name', label: '员工姓名' },
];

export function OrgMembersPage() {
  return (
    <TreeTableTemplate
      title="组织与权限"
      treeData={treeData}
      rootNode={{ key: 'all', label: '全部组织' }}
      onTreeSelect={(key) => console.log('选中节点', key)}
      columns={columns}
      fetchData={async (): Promise<PageResponse<Record<string, unknown>>> =>
        ({ list: [], total: 0, pageNum: 1, pageSize: 10 })}
    />
  );
}
```

### 页面骨架规则（后台管理系统标准结构）

AI 生成完整后台页面时，**必须使用** **`AdminLayoutTemplate`**——它把「左侧导航 CompanySidebar + 顶部页签 CompanyMultiTabs + 内容区」整条骨架固化成一个组件：页签状态、菜单高亮联动、间距契约全部由组件内部托管。**禁止手动拼装 CompanySidebar + CompanyMultiTabs**（仅当需要完全自定义布局时才作为高级用法）。不允许只生成内容区而遗漏骨架。

#### 内容区页面类型选择

| 页面类型 | 使用组件 | 典型场景 |
|---|---|---|
| 列表页 | `SmartListTemplate` | 用户管理 / 订单列表 / 数据查询 |
| 统计列表页 | `StatisticsListPage` | 仪表盘 / 运营数据 / 报表 |
| 左树右表页 | `TreeTableTemplate` | 组织/分类树过滤列表（组织与权限、区域设备） |
| 表单页（独立页） | `FormPageTemplate` | 字段多 / 多 Tab / 含子表的新建、编辑、配置 |
| 抽屉表单 | `DrawerFormTemplate` | 轻量新增 / 编辑（字段少） |
| 详情页（独立页） | `DetailPageTemplate` | 多 Tab / 子表 / 大量字段的详情 |
| 抽屉详情 | `DrawerDetailTemplate` | 轻量只读查看（字段少 / 单 Tab） |

#### 骨架布局契约（间距已固化在组件内部，无需关心）

```text
┌──────────────┬────────────────────────────────────────┐
│              │ CompanyMultiTabs（高 40px，组件内部自管） │
│  Company     ├────────────────────────────────────────┤
│  Sidebar     │ 内容区（组件内部：零间距滚动容器）        │
│ （AdminLayout│  flex:1; overflow:auto; min-width:0     │
│  Template    │ ┌────────────────────────────────────┐ │
│  内部自管）   │ │ 业务模板（自带全部内间距）             │ │
│              │ │  · padding: 0 12px（左右）           │ │
│  域切换       │ │  · 48px 页头（标题+计数+视图切换）     │ │
│  一级菜单     │ │  · background: --color-bg-layout    │ │
│  二级菜单     │ │  · 筛选区/表格/分页间距内部处理         │ │
│  收藏夹       │ └────────────────────────────────────┘ │
│  用户信息     │                                        │
└──────────────┴────────────────────────────────────────┘
```

**间距契约一句话**：骨架层零间距、模板层全托管——这两层都在 `AdminLayoutTemplate` 内部实现，业务代码不需要也不应该写任何 wrapper 样式。

#### 最小骨架示例（pages 配置式，点菜单自动开页签）

**目标：左侧导航与官方「布局模板」代码演示长得一样。** 一级图标栏结构（首页 / 收藏 / 底部超级搜索）由组件**默认值**提供，与官方 demo 相同——**无需显式传 `firstMenus` / `systemBottomMenus`**（除非用户明确要求定制）。AI 只需提供 `businessMenus`（icon 可省略自动匹配）+ `homeTab`/`homeContent` 成对传入：

```tsx
import { AdminLayoutTemplate, SmartListTemplate, CompanyMessage } from '@donglegeyu/company-ui';
import type { SidebarDomain, SidebarMenuItem, SidebarUserInfo, FieldDefinition } from '@donglegeyu/company-ui';

const domains: SidebarDomain[] = [{ id: 1, domainName: '华东大区' }];
const userInfo: SidebarUserInfo = { id: 1, username: 'admin', nickname: '系统管理员' };

// icon 可省略：组件按 label 关键词自动匹配（见下方「自动匹配机制」）
const businessMenus: SidebarMenuItem[] = [
  { key: 'user', label: '用户管理', children: [
    { key: 'user-list', label: '用户列表', path: '/user/list' },
  ] },
  { key: 'role', label: '角色权限', children: [
    { key: 'role-list', label: '角色列表', path: '/role/list' },
  ] },
  { key: 'dept', label: '部门管理', children: [
    { key: 'dept-list', label: '部门列表', path: '/dept/list' },
  ] },
];
const fields: FieldDefinition[] = [
  { key: 'username', label: '用户名', type: 'input' },
  { key: 'action', label: '操作', type: 'item', width: 180 },
];

export function AdminPage() {
  return (
    <AdminLayoutTemplate
      style={{ height: '100vh' }}
      // 一级图标栏（首页+收藏）与底部「超级搜索」由默认值提供（demo 同款），勿自创
      // logo 可省略：@1.2.39+ 内置默认 Logo（随包 data URI）；传项目路径覆盖；传 "" 回退品牌名首字母
      brandName="物资管理系统"
      domains={domains}
      businessMenus={businessMenus}
      userInfo={userInfo}
      onLogout={() => CompanyMessage.info('退出登录')}
      onDomainChange={(d) => console.log('switch domain', d.domainName)}
      homeTab={{ key: 'home', label: '首页' }}
      homeContent={<div style={{ padding: 24, fontSize: 14 }}>首页</div>}
      pages={[
        { key: 'user-list', label: '用户列表', path: '/user/list',
          component: <SmartListTemplate title="用户列表" fields={fields} dataSource={[]} /> },
      ]}
    />
  );
}
```

**Demo 同款导航核对清单**（生成后自查）：

1. 一级图标栏从上到下：Logo/品牌 → 业务域 → `首页`(home) → `收藏`(favorites) → 业务菜单图标（最多 `visibleMenuCount=6` 个，多出进「更多应用」抽屉）→ 底部 `超级搜索`(search) → 用户信息卡。**其中「首页/收藏/超级搜索」由组件默认值提供（即官方 demo 结构），无需传参**；业务图标来自 `businessMenus[].icon`（省略时自动匹配）
2. `homeTab` + `homeContent` 成对传入（无默认值，漏传则点「首页」无落地页签）
3. 图标名只能用 `SvgIcon` 精选字典里真实存在的名字，**禁止编造**（编造的图标名会渲染为空白）

**自动匹配机制**：菜单不传 `icon` 时，组件按 `label` 关键词自动匹配内置图标（如「用户/会员/客户」→ `people-top-card`、「商品/物料」→ `commodity`、「订单/销售」→ `order`、「库存/仓库」→ `file-cabinet`、「财务/账单」→ `wallet`、「报表/统计」→ `table`），无命中兜底 `folder-open`。传了无效 `icon` 名时开发环境有控制台警告并回退关键词匹配。**因此业务菜单可以完全不写 icon**。

**图标清单**（SvgIcon 精选字典全集 61 个，已对照组件库「图标库」模块 /icon-library 逐字核实；名字必须完全一致，**禁止编造**——未命中精选的名字回退全量 sprite，普通项目未加载 sprite 时渲染空白）：

| 分类 | 图标名 |
|---|---|
| 系统导航（13） | `home` `setting` `logout` `favorites` `star` `star-fill` `pin` `pushpin` `bookmark` `tag` `config` `tool` `radar` |
| 业务通用（18） | `people-top-card` `doc-search` `order` `shopping-cart-del` `buy` `commodity` `file-cabinet` `message-security` `comments` `table` `box` `database-config` `wallet` `scan-setting` `category-management` `user-positioning` `all-application` `folder-open` |
| 操作交互（17） | `search` `edit` `writing-fluently` `more-one` `more` `more-three` `check-one` `close` `add-one` `minus-one` `delete-four` `save` `preview-open` `preview-close-one` `copy` `zoom-in` `zoom-out` |
| 布局排版（8） | `drag` `density` `more-app` `hamburger-button` `waterfalls-h` `list` `pic` `equalizer` |
| 箭头方向（5） | `down` `up` `left` `right` `refresh` |

一级 `businessMenus` 显式传 `icon` 时的推荐值：用户管理 `people-top-card`、角色/权限 `config`、部门/分类 `category-management`、商品 `commodity`、订单 `order`、采购 `buy`、库存 `file-cabinet`、财务 `wallet`、报表 `doc-search`、系统 `database-config`、消息 `comments`、工具 `tool`。⚠️ 注意：省略 `icon` 时自动匹配的结果可能与上表不同（源码关键词表：角色/权限→`message-security`、报表/统计→`table`、系统/设置→`setting`）——想要上表图标就必须显式传。
全量 2658 个 IconPark 图标只能通过 `href` + 已加载的 sprite 引用，**不要**把那些名字当菜单 `icon` 用。

这就是全部——没有手动页签状态、没有菜单高亮联动、没有内容区 wrapper（零间距容器在组件内部）。

#### AdminLayoutTemplate 核心 Props（businessMenus 唯一必填，其余业务建议必传）

| Prop | 类型 | 说明 |
|---|---|---|
| `businessMenus` | `SidebarMenuItem[]` | ⚠️ **唯一类型必填**。业务菜单全集（驱动「更多应用」抽屉 + 二级菜单）；二级栏内容由组件按当前/悬浮的一级菜单自动派生，**无需也不存在 `secondMenus` prop** |
| `brandName` | `string` | 建议必传：品牌名称（无 Logo 时显示首字母），如 `"物资管理系统"` |
| `domains` | `SidebarDomain[]` | 建议必传：业务域下拉数据（缺了下拉空白） |
| `userInfo` | `SidebarUserInfo` | 建议必传：左下角用户信息卡 |
| `onLogout` | `() => void` | 建议必传：退出登录回调（缺了无退出功能） |
| `pages` | `AdminLayoutPageItem[]` | 建议必传：页面配置（key 与菜单联动），点菜单自动开页签并渲染对应 component |
| `onDomainChange` | `(domain: SidebarDomain) => void` | 建议传：切换业务域回调（业务侧在此重新拉取菜单） |
| `logo` | `string` | 顶部 Logo 路径（**@1.2.39+ 可省略**：内置默认 Logo 随包分发，data URI 零网络）。传项目自己的路径覆盖；传 `""` 回退 `brandName` 首字母。**禁止照抄文档 demo 的 `/logo-dl.svg`**（文档站专属资产，真实项目 404） |

**高级 Props 全部可选**（`tabs` / `activeTabKey` / `defaultActiveKey` / `defaultFavorites` / `customNavMenus` / `homeTab` / `homeContent` / `tabExtra` 等）：页签状态默认组件内部自管——点菜单自动开页签/激活、关页签自动切相邻页签。仅当需要与路由同步时才传受控 props。

**导航结构 Props（可选，默认值即官方 demo 结构）**：

| Prop | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `firstMenus` | `SidebarMenuItem[]` | 首页 + 收藏 | 最左一级图标栏（含图标，如 `{ key: 'home', label: '首页', icon: 'home' }`） |
| `systemBottomMenus` | `SidebarMenuItem[]` | 超级搜索 | 一级图标栏底部固定菜单（默认 `{ key: 'super-search', label: '超级搜索', icon: 'search' }`，即 demo 同款；勿自创「系统设置」等项） |
| `visibleMenuCount` | `number` | `6` | 一级业务导航最多可见数量，超出自动收进「更多应用」抽屉 |
| `customNavMenus` | `SidebarMenuItem[]` | 取 `businessMenus` 前 `visibleMenuCount` 项 | 受控快捷导航（需持久化用户自定义排序时才传，配套 `onCustomNavUpdate`） |
| `bottomExtra` | `ReactNode` | - | 一级侧栏底部插槽（系统菜单之下、个人信息之上），放版本号/帮助入口等自定义内容 |
| `onDomainPopoverOpenChange` | `(open: boolean) => void` | - | 业务空间弹层展开/收起回调（打开时才拉取最新空间列表） |
| `homeTab` / `homeContent` | `MultiTabHomeConfig` / `ReactNode` | - | 首页页签配置与首页内容（**建议成对传**，无默认值，漏传点「首页」无落地页签） |

> ⚠️ 生成的页面导航结构与官方 demo 不一致时，**优先排查**：`homeTab`/`homeContent` 是否漏传、`businessMenus[].icon` 是否传了编造的名字、是否多余传了自创的 `firstMenus`/`systemBottomMenus`——典型现象：业务菜单超过 6 个时多出的菜单默认收进「更多应用」抽屉；没传 `homeTab`/`homeContent` 时一级栏「首页」图标点不出内容。

**内容模式二选一**：

1. `pages` 配置式（推荐）：key 与菜单联动，点菜单自动渲染对应 component
2. `children` 兜底：直接放业务模板（`pages` 无匹配页签时渲染）

#### 数据契约（AdminLayoutTemplate props 用）

```ts
// ⚠️ 字段名必须和这里一致，否则渲染空白
interface SidebarDomain { id: number | string; domainName: string; }  // ⚠️ 是 domainName，不是 name！
interface SidebarMenuItem { key: string; label: string; path?: string; icon?: string; iconNode?: React.ReactNode; /* 优先于 icon，完全遮蔽库图标——仅限内置集没有的图标，禁传 antd 图标 */ children?: SidebarMenuItem[]; }
interface SidebarUserInfo { id?: number | string; username?: string; nickname?: string; realName?: string; avatar?: string; }
interface SidebarFavoriteItem { menuKey: string; menuLabel: string; menuPath?: string; sort?: number; }
interface MultiTabItem { key: string; label: React.ReactNode; path?: string; closable?: boolean; disabled?: boolean; }
interface AdminLayoutPageItem { key: string; label: string; path?: string; component?: React.ReactNode; closable?: boolean; }
```

#### 手动拼装（仅高级用法）

`CompanySidebar` + `CompanyMultiTabs` 仍独立导出，但**仅当 AdminLayoutTemplate 无法满足**（如完全自定义布局、页签与复杂路由系统深度耦合）时才手动拼装。手动拼装需要正确处理 CompanySidebar 的 24 个 props、页签增删联动和零间距内容区 wrapper——详见组件文档。**普通后台页面一律用 AdminLayoutTemplate。**

***

## 六、高频反模式（AI 最容易犯的 29 个错）

### 组件已自带能力（AI 勿手加）——先看这张表再写任何装饰

核心心智：**文档告诉你「该用什么组件」，这张表告诉你「哪些能力组件已自带、你只需传数据/配置」**。给已自带的能力再手加一层 = 视觉/行为不一致。

| 能力 | 组件已自带 | AI 勿手加 |
|---|---|---|
| 导航图标 | `SidebarMenuItem` 不传 `icon` 时**按 label 关键词自动匹配**内置图标（如「用户管理」→ `people-top-card`、「商品」→ `commodity`），兜底 `folder-open` | ❌ 勿传 `iconNode={<SettingOutlined/>}` 等 antd 图标——源码里 `iconNode || <SvgIcon>`，传了会**完全遮蔽**库图标系统，线性/填充风格混用 |
| 品牌 Logo | `@1.2.39+` 内置默认 Logo（随包 data URI） | ❌ 勿自传 `logo="/logo.svg"`——仅当用户明确要求自定义品牌时才传 |
| 导航结构 | `firstMenus` 默认（首页+收藏）+ `systemBottomMenus` 默认（超级搜索），即官方 demo 结构 | ❌ 勿自创 `systemBottomMenus=[{ key: 'system-settings', ... }]` 等导航项——默认值就是 demo 同款 |
| 后台骨架 | `AdminLayoutTemplate` 内置侧边栏+页签+内容区 | ❌ 勿手拼 `CompanySidebar + CompanyMultiTabs`（高级用法除外） |
| 内容区间距 | 业务模板自带内边距+背景色，`AdminLayoutTemplate` 内部零间距容器 | ❌ 勿在 `contentStyle`/外层容器加 padding/margin/background |
| 工具栏按钮 | 模板工具栏为**纯文字** `CompanyButton` | ❌ 勿给按钮加 antd icon，与官方 demo 不一致 |
| 头部统计/装饰 | 头部由业务模板管理 | ❌ 勿自创 `titleExtra` 统计标签（「共 X / 启用 X」）——用户没提计数就不传 |

**写任何装饰/图标/额外 UI 到业务模板前，先自问：这个能力组件是否已自带？若是，只传数据/配置，不手加。**

| # | 反模式 | 正确做法 |
|---|---|---|
| 1 | `import { Button } from 'antd'` | `import { CompanyButton } from '@donglegeyu/company-ui'` |
| 2 | `style={{ color: '#F95914' }}` | `style={{ color: token.colorPrimary }}`（用 `useToken()`） |
| 3 | `data.records` | `data.list`（PageResponse 的字段是 `list`） |
| 4 | `<Button type="primary">` | `<CompanyButton type="primary">` |
| 5 | `export default function Foo()` | `export function Foo()` 或 `export const Foo = () =>` |
| 6 | `function handle(data: any)` | 定义 `interface` 并使用 |
| 7 | CSS 里写 `!important` | 用 ConfigProvider 组件级覆盖或内联 style |
| 8 | `Space direction="vertical"` | `Space orientation="vertical"`（antd 6 废弃 `direction`） |
| 9 | `size="middle"` | `size="medium"`（antd 6 默认值改为 `medium`） |
| 10 | 忘记 `ThemeProvider` 包裹 | 入口必须 `<ThemeProvider><App /></ThemeProvider>` |
| 11 | 凭记忆写 props 名称 | 涉及业务模板组件（`SmartListTemplate`/`CompanySidebar`/`StatisticsListPage` 等）时，**先查阅组件库类型定义**（`node_modules/@donglegeyu/company-ui/dist/es/index.d.ts`）确认 props 名称，避免因版本差异导致 prop 拼写错误（如 `SidebarDomain` 实际字段是 `domainName` 而非 `name`） |
| 12 | 手动拼装 Filter + Table + Pagination | **禁止手动拼装列表页**！用 `SmartListTemplate` 一行搞定。也别用 `<CompanyInput placeholder="用户名：">` 当筛选项——placeholder 不是 label，用 `FieldDefinition.label` |
| 13 | 内容区外层加 `padding` / `margin` / `background` 导致间距叠加 | **业务模板自带内边距和背景**（`SmartListTemplate` 有 `padding: 0 12px` + `--color-bg-layout` 背景）。用 `AdminLayoutTemplate` 时零间距容器在组件内部、`contentStyle` 禁止加 padding/margin/background；手动拼装时内容区容器只写 `flex: 1; overflow: auto; min-width: 0` |
| 14 | 自创用户没要的插槽内容（如标题旁统计标签「共 X / 启用 X」）、工具栏用图标按钮 | **插槽纪律**：统计标签是自定义 titleExtra 而非模板内置，用户没提计数就不传；工具栏按钮一律 `CompanyButton` + 文字标签；行内操作用 `ActionCell` 配 `bodyCell`（详见「插槽纪律」一节） |
| 15 | `iconNode: <SettingOutlined />`（antd 图标进菜单） | `icon: 'setting'` 字符串键（键名查 `/icon-library` 精选集）；业务菜单可不写 icon，**组件按菜单名自动匹配**。iconNode 仅限内置图标集没有的图标，禁止传 `@ant-design/icons` 组件（视觉风格不一致） |
| 16 | `<CompanyTag color="blue">`（preset 色板名） | **preset 色板名（blue/purple/cyan/gold 等约 20 个）是 antd 静态硬编码，绕过主题治理**，渲染出默认蓝。标签颜色一律用语义名 `success` / `processing` / `warning` / `error` / `default`（走品牌化语义 token）或品牌 hex |
| 17 | 一个列表多个字段都用彩色标签（状态/等级/推送/类型全上标签） | **非必要不用标签**——标签样式一多列表显得杂乱。一般仅当前列表的**核心状态字段**用标签（1 个为宜），其余字段用纯文本/徽标等弱样式 |
| 18 | 新增表单用 `CompanyModal` | 新增/编辑表单统一用 `DrawerFormTemplate`；`CompanyModal` 只做二次确认 |
| 19 | 同一列表新增用 Drawer、编辑用 Modal（或反之） | **同一列表的新增/编辑形态必须一致** |
| 20 | 把 `FormPageTemplate` 放进 Drawer | `FormPageTemplate` 是 `position: absolute; inset: 0` 的页面骨架，只能作为独立页；抽屉用 `DrawerFormTemplate` |
| 21 | 每个业务页手写 Drawer footer（取消/保存/loading/拦截关闭） | 统一用 `DrawerFormTemplate`，footer、`maskClosable={false}`、保存中拦截关闭均已内置 |
| 22 | 用表单抽屉 `DrawerFormTemplate` 做只读详情 | 只读详情用 `DrawerDetailTemplate`（440px、遮罩可关、结构化头部）；表单抽屉 `maskClosable=false` + footer 操作栏的约定与只读场景相悖 |
| 23 | 手拼 `CompanyDrawer` + children 描述列表当详情抽屉 | 统一用 `DrawerDetailTemplate`：顶部固定/内容区滚动/Tab 切换/宽度口径均已内置，禁止各页重复实现滚动结构 |
| 24 | AI 动作直连接口：把模型返回的 action 直接 `fetch` / 调用业务 API | 所有 AI 发起的动作必须经 `AiActionGuard` 的 `run` 走策略/确认/实时权限/幂等/审计，禁止绕过闸门 |
| 25 | 权限结果缓存复用：`checkPermission` 只调一次、结果存 state 或跨动作复用 | 每次 `run` / `canRun` 都实时调用 `checkPermission`，组件不缓存任何权限结果 |
| 26 | 未知动作默认放行：策略表里没登记就直接执行 | 白名单 + 默认拒绝：未知动作一律返回 `{ ok: false, reason: 'denied' }` |
| 27 | 把新增/导出/批量删除等业务按钮塞进 `titleActions`（列表页标题区），或在 `StatisticsListPage` / `TreeTableTemplate` 里把业务按钮放进 `toolbarRightExtra` / 不存在的 `toolbarActions` | **标题区只放帮助入口**（「快速上手」）。业务按钮位置按家族固定：`SmartListTemplate` → `toolbarActions`；`StatisticsListPage` / `TreeTableTemplate` → **`toolbarLeftExtra`（与内置「列设置/密度/刷新」同组，渲染在其左侧）**，`toolbarRightExtra` 只放轻控件。标题区空间窄、与页面级操作语义混淆，窄屏下会挤压标题（详见「列表页按钮布局纪律」一节与「〇.五 速查表」） |
| 28 | 模板扩展点自创结构 / 用 antd 原生组件替代官方示例（如月份选择器裸用 `DatePicker`、操作列手拼按钮） | 先查 `docs/` 对应组件文档的「代码演示」并原样复用：月份选择器 = `CompanyDropdown` + `type="text"` 按钮 + `slp-month-trigger` 类；操作列 = `ActionCell`。自创结构会丢 `slp-*` 样式联动、主题 Token 与弹层定位（详见红线 8） |
| 29 | 删除按钮默认写成 `danger` 危险色（操作列、工具栏批量删除） | 删除默认主色（`type="primary"` 或默认按钮样式），用 `ActionCell` 的 `confirm: true` + `confirmTitle` 做二次确认；同容器已有主色「新增」时，删除用默认或 `type="text"` 按钮；二次确认弹层主操作、不可恢复批量删除等确需红色的场景先与用户确认（详见「列表页按钮布局纪律」第 6 条） |

***

## 七、完整导入清单速查

```tsx
// 基础组件（按需）
import {
  CompanyButton,
  CompanyInput,
  CompanySelect,
  CompanyTable,
  CompanyDatePicker,
  CompanyModal,
  CompanyDrawer,
  CompanyMessage,
  CompanyForm,
  CompanyTag,
  CompanySpace,
  // ... 其他 CompanyXxx
} from '@donglegeyu/company-ui';

// 共享组件
import {
  ActionCell,
  BaseInfoForm,
  EllipsisText,
  PageTitle,
  SectionTitle,
  FormFooterActions,
} from '@donglegeyu/company-ui';

// 业务模板
import {
  AdminLayoutTemplate,   // ⭐ 后台骨架（优先用，禁止手动拼 Sidebar + MultiTabs）
  SmartListTemplate,
  StatisticsListPage,
  FormPageTemplate,
  DrawerFormTemplate,
  DetailPageTemplate,
  CompanySidebar,        // 高级用法：手动拼装骨架时才用
  CompanyMultiTabs,      // 高级用法：手动拼装骨架时才用
  FilterForm,
  ColumnSettingsPanel,
  AiActionGuard,         // AI 动作闸门：AI 发起的动作必须经此执行
  useAiAction,           // 读取 canRun / run / undo
} from '@donglegeyu/company-ui';

// 主题
import { ThemeProvider, companyTheme, designRules } from '@donglegeyu/company-ui';

// 类型
import type {
  FieldDefinition,
  ColumnField,
  FormField,
  DetailFieldItem,
  DetailTagItem,
  DetailTabItem,
  StatisticCardConfig,
  StatisticsFilterField,
  StatisticsColumn,
  PageResponse,
  SidebarMenuItem,
  SidebarDomain,
  MultiTabItem,
  BaseInfoFormRef,
} from '@donglegeyu/company-ui';

// antd 白名单（仅这些可直接用）
import { Space, Tag, Form, Row, Col, theme } from 'antd';
```

***

## 八、防白屏清单

生成代码后必须逐项确认：

- [ ] 入口文件有 `createRoot().render()` 挂载到 DOM

- [ ] 应用被 `<ThemeProvider>` 包裹

- [ ] 读取嵌套对象用可选链 `data?.result?.list`

- [ ] 数组操作前兜底 `(list || []).map(...)`

- [ ] 异步操作用 `try...catch` 包裹

- [ ] 无 `any` 类型

- [ ] 无 antd 原生组件（白名单除外）

- [ ] 无硬编码颜色

- [ ] 无 `!important`

- [ ] 无默认导出

- [ ] 业务模板组件 props 已查阅类型定义确认（而非凭记忆）

***

## 九、生成后自动校验（治理闭环环节③）

生成代码不是终点，**校验通过才是**。八条红线与数据契约已做成可执行检查（`ai-lint.mjs`，零依赖纯 Node），生成后必须运行并修复至 0 error：

```bash
curl -O https://raw.githubusercontent.com/donglegeyu/company-ui-skills/main/scripts/ai-lint.mjs
node ai-lint.mjs src/
```

| 规则 | 级别 | 检查内容 |
|---|---|---|
| `no-antd-import` | error | 从 antd 导入白名单外组件（`import type` 类型导入豁免） |
| `no-hardcoded-color` | error | 硬编码 `#hex` / `rgb()` 颜色 |
| `no-important` | error | 样式 `!important` |
| `no-any` | error | `any` 类型 |
| `no-default-export` | error | 默认导出 |
| `no-antd-icon-node` | error | `iconNode` 传 antd 图标 |
| `page-response-contract` | warning | `.records` / `dataList`（PageResponse 字段是 `list`） |
| `prefer-template` | warning | CompanyTable+CompanyPagination 手动拼列表 / 手动拼 CompanySidebar+CompanyMultiTabs |
| `antd-6-api` | warning | `direction="vertical"`（用 orientation）/ `size="middle"`（用 medium） |
| `no-preset-tag-color` | warning | `<CompanyTag color="blue">` 等 preset 色板名（绕过主题治理，用语义名 success/processing/warning/error/default） |
| `excessive-tags` | warning | 单文件标签使用过多（≥6 处）——一般仅列表核心状态字段用标签，非核心字段用纯文本 |

**工作流：生成 → 校验 → 修复 → 复跑，直至 0 error**。warning 逐条确认，确属例外加豁免注释（行尾 `// lint-ai-disable-line`，文件头 `/* lint-ai-disable 规则名 */`）并注明原因——豁免是例外登记，不是绕过规范。治理闭环完整模型（五环 / 漂移四来源对策 / 主观意见三级分流 / 回写流程）见文档站「治理闭环 Governance」页。

### 删除按钮配色闸门（verify-no-danger-delete）

删除配色有独立闸门（`scripts/verify-no-danger-delete.mjs`，零依赖）。**该检查存在，命中即非零退出**：

```bash
node scripts/verify-no-danger-delete.mjs        # 默认扫 .trae/skills/**/*.md + docs/**/*.md 的代码块
node scripts/verify-no-danger-delete.mjs src/   # 扫任意业务源码目录
```

判定：`<CompanyButton danger>删除 / 移除 / 清空…</CompanyButton>`、操作项对象 `{ label: '删除', danger: true }`。白名单：`okButtonProps` / `okType="danger"`（二次确认弹层主操作）、Menu / Dropdown 危险菜单项、`danger` 变体 API 演示、`danger?: boolean` 类型声明。

***

## 十、与已有 Skill 的关系

| Skill | 定位 | 何时用 |
|---|---|---|
| `company-ui-for-agents`（本 Skill） | 组件库消费总入口，规则基座 | 任何使用 company-ui 的代码生成 |
| `pc-prototype-builder` | PC 原型一键生成 | 快速搭建后台系统原型 |
| `smart-list-template-builder` | 智能列表页还原 | 1:1 还原标准列表页 |
| `dumi-theme-customizer` | Dumi 主题定制 | 修改文档站点样式 |

本 Skill 是其他三个 Skill 的规则基础——`pc-prototype-builder` 和 `smart-list-template-builder` 的代码生成规则均源自本 Skill 的八条红线和组件清单。

***

## 版本历史

| 版本 | 日期 | 变更 |
|---|---|---|
| 1.14.0 | 2026-12-03 | 对齐 `@donglegeyu/company-ui@3.0.0` 破坏性变更 + 共享组件 16→18：运行时 CSS 变量前缀 `--ant-*` → `--cy-*`（GlobalTheme `cssVar: { prefix: "cy" }`，色值与 DOM 类名 `.ant-*` 零变化，业务侧读 `--ant-*` 变量迁移为 `var(--cy-xxx, <antd 官方值兜底>)`，红线 2 同步补口径）；新增 `AttachmentUpload`（受控附件管理，`onUpload` 业务注入）与 `EditableDetailList`（行级保存制可编辑明细表，ref `checkEditingRows` 保存前检查）两个嵌入型组件；`ActionCell` 按钮/下拉项支持 `disabled`；`FormFooterActions` 新增 `extra` 插槽（渲染在取消/确定左侧）；`SectionTitle` 新增 `titleExtra` 插槽 |
| 1.13.5 | 2026-11-26 | `TreeTableTemplate` 右表改内置 ListPage（复制自 `StatisticsListPage` 独立演进，公开导出 `ListPage`/`ListPageProps`）：新增 `showNodeInfo`（选中节点路径面包屑，默认显示）+ `nodeInfoExtra` 插槽（节点信息行右侧放状态标签）；左树独立滚动（滚动条滚动时显示）+ 节点文字省略 + `treeWidth` 默认 232→360；`ViewSwitcher` 保存成功后触发 `onSchemeChange`（宿主页据此应用条件）；`ApprovalActionBar` 流程节点移除 `duration`/`comment` 字段（审批意见由时间线承载）+ 流程抽屉滚动条布局修复 |
| 1.13.4 | 2026-11-25 | 业务模板 14→15（计数 12 为过时值一并修正）：新增 `ApprovalActionBar` 审批操作栏（同意/驳回/转办/加签/查看流程按钮集合可配置 + 内置操作抽屉，`onAgree`/`onReject`/`onTransfer`/`onAddSign` 回调注入，组件不发请求；配套 `ApprovalFlowDrawer` 可独立使用）；`TreeTableTemplate` 新增 `treeAddArea`（左树底部自定义操作区，多按钮并排平分宽度，设置后替代 `onTreeAdd` 默认按钮） |
| 1.13.3 | 2026-11-23 | 共享组件 15→16：新增 `CompanyAccountSwitcher`（多账号切换面板——账号列表 + 当前项对勾 + 登录更多入口 + 移除按钮，纯 UI 受控，登录/会话逻辑业务侧自接）；`CompanySidebar` / `AdminLayoutTemplate` 头像下拉新增 `accountSwitcher`（传入后出现「切换账号」入口，下拉原地切换为面板，飞书式两级气泡）与 `userMenuExtra`（自定义入口插槽）插槽，`onThemeSettings` 移除 |
| 1.13.2 | 2026-11-19 | **插槽口径反转**（承接 1.13.1）：`SmartListTemplate` 的 `titleExtra` 装配顺序统一为「分割线 → 视图切换（恒渲染）→ 自定义标签」（与 `StatisticsListPage` / `TreeTableTemplate` 对齐，消除两套装配）；`titleActions` 确立为**长期正式插槽**（非过渡 prop），`titleRightActions` 标注废弃仅兼容保留；工具栏：`StatisticsListPage` / `TreeTableTemplate` 的 `toolbarLeftExtra` 从筛选后移到**内置「列设置/密度/刷新」同组左侧**（业务按钮与内置图标紧挨，搜索框/筛选仍在最左），`toolbarRightExtra` 只放轻控件；速查表 / 两层插槽模型 / 纪律表 / 规则 2·4·5 / StatisticsListPage props 表 / 反模式 27 同步反转；Skill 版本引用行残留 1.13.0 修正为实时一致 |
| 1.13.1 | 2026-11-19 | ~~插槽纪律补两层插槽模型~~（该版本把 `titleActions` 误标为「过渡 prop 收敛到 `titleExtra`」，方向定反，已在 1.13.2 反转）；保留有效部分：`PageTitle` 本体仅 2 个源码插槽（`titleExtra` / `actions`）的两层模型阐述、各模板映射关系列明、`titleSuffix` 废弃别名、SmartListTemplate 头部迁移到 `PageTitle` 组件渲染 |
| 1.13.0 | 2026-11-19 | 共享组件 14→15：新增 `PageTitleActions`（页面标题右侧操作区——`.Text` 描述文字三级灰 / `.Link` 主色链接 / 裸字符串自动套灰、按钮原样透出，样式内置免手写 span+style）；插槽纪律 `titleActions` 允许内容与列表页按钮布局规则 4 同步指向该组件；修正头部 `version` 与 For Agents 页「当前 Skill 版本」残留 1.12.5 |
| 1.12.7 | 2026-11-19 | 补 `DrawerDetailTemplate` 速查章节（Props 表 + 最小示例，此前仅散见规则无示例）；`llms.txt` 索引版补齐 `TreeTableTemplate` / `DrawerFormTemplate` / `DrawerDetailTemplate` 三个最小示例章节——此前索引仅覆盖 5 个模板，AI 只读 llms.txt 时无法感知抽屉/左树右表模板的存在 |
| 1.12.6 | 2026-11-19 | **修正按钮位置错误约定**（实战踩坑：`StatisticsListPage` / `TreeTableTemplate` 新增按钮 3 次返工才命中）：新增「〇.五 列表页工具栏按钮位置速查表」置于文件头部（两家族 API 差异 + 默认槽位确定性答案）；修正原错误指引「`StatisticsListPage` 新增放 `toolbarLeftExtra`」→ **新增/导出等主业务按钮放 `toolbarRightExtra`（列设置图标左侧，官方 demo `demo-statistics-list-page-basic` / `demo-tree-table-template-basic` 固定位置）**，`toolbarLeftExtra` 只放视图切换等次级工具；插槽纪律表标注各槽所属模板家族；反模式 27 扩充（含「放进不存在的 toolbarActions」变体）；同步修正 `llms.txt` slot discipline（titleActions 不再写 CompanyButton groups）与 `llms-full*.txt` StatisticsListPage props 表 |
| 1.12.5 | 2026-11-18 | `CompanySidebar` 交互与图标体系增强：红线 7 图标行为修正——`icon` 未命中内置精选集时**原样透传按 Sprite symbol 渲染**（不再回退关键词匹配，需业务侧已加载对应 sprite，dev 警告去重）；hover 预切换精准化（relatedTarget 判向：来自二级栏预览/连续滑动保持/移向内容区立即恢复，点击是明确导航意图清 hover 预览）；MoreMenuDrawer 分组标题可点击、搜索面板改点击展开；业务空间切换按域缓存导航状态（`navStateMap` 模式见文档 demo） |
| 1.12.4 | 2026-11-18 | `CompanySidebar` 侧边栏升级：移除 `secondMenus` prop（二级栏内容由组件按当前/悬浮一级菜单自动派生 + hover 预切换，业务 store 不被 hover 污染）；新增 `bottomExtra` 底部插槽与 `onDomainPopoverOpenChange` 业务空间弹层回调；AdminLayoutTemplate 速查章节同步（含「无需也不存在 secondMenus prop」防旧示例残留提示） |
| 1.12.3 | 2026-11-18 | `TreeTableTemplate` 左树交互增强：节点 hover 操作从三按钮改「更多」下拉菜单（新增/编辑/删除）；新增 `onTreeAdd` / `treeAddText`（底部新增按钮，树超一屏时 sticky 吸底）；For Agents 页「当前 Skill 版本」残留 1.12.1 修正为实时一致 |
| 1.12.2 | 2026-11-18 | 详情承载形态按复杂度分流：选型表「只读查看」拆为两行（字段少 / 单 Tab → 抽屉 `DrawerDetailTemplate`；多 Tab / 子表 / 大量字段 → 独立详情页 `DetailPageTemplate`），复杂查看与复杂编辑同样具备整页逃生口，避免多 Tab 详情被塞进 440px 抽屉；内容区页面类型表「抽屉表单」移除「只读查看」（消除与反模式 22 的矛盾），补「详情页（独立页）/ 抽屉详情」两行；修正「Skill 版本」引用行 1.12.0 漏改；补 `TreeTableTemplate` 覆盖（业务模板清单 + 页面类型选型表 + 速查章节，含最小示例） |
| 1.12.1 | 2026-11-17 | 图标系统二次迭代：精选图标名修正（`delete-two` → `delete-four`），生成产物改紧凑单行格式（all-icons.tsx 24007 行体积优化），文档站 For Agents 页「当前 Skill 版本」残留 1.9.2 修正为实时一致 |
| 1.12.0 | 2026-11-16 | `DrawerDetailTemplate` 按「线索推送配置详情」设计稿重构：新增结构化头部 Props（`name` / `tags` / `titleActions` / `fields`），默认宽度 640→440（表单/详情抽屉统一 440），禁用 bordered 描述表格（窄抽屉崩坏），字段统一「label：value 纯文字行」 |
| 1.11.0 | 2026-11-12 | 红线 8 新增第 5 条：用户报 `demo-xxx` slug 时，到 `docs/template-components/*.md` grep `{#demo-xxx}` 定位对应「代码演示」并原样复用实现（slug = `demo-` 前缀 + 英文 kebab-case，同组件内唯一）；配套 6 个业务模板文档全部 demo 标题注入 `{#demo-xxx}` 稳定锚点（remark 插件 + 文档站 demo 标题旁可点击复制 chip），锚点/TOC/滚动高亮零回归 |
| 1.10.0 | 2026-11-12 | 组件清单对齐 `@donglegeyu/company-ui@2.0.0` 破坏性变更：共享组件表「视图保存抽屉 `FilterOptionsDrawer`」→「视图切换器 `ViewSwitcher`」（FilterOptionsDrawer 收编为 ViewSwitcher 内置保存抽屉，不再从包根导出）；`StatisticsListPage` 新增 `viewEndpoint` / `onViewChange` Props（传入后标题右侧挂载视图切换器，与 `SmartListTemplate` 口径一致） |
| 1.9.2 | 2026-11-06 | 新增删除按钮配色自动闸门 `verify-no-danger-delete.mjs`：扫描 Skill 示例 / `docs/` 代码演示 / 业务源码，命中「删除类按钮 + `danger`」即非零退出（白名单：`okButtonProps` / `okType="danger"`、Menu·Dropdown 危险菜单项、`danger` 变体 API 演示、类型声明）；接入 `verify:skill-examples`（`prepublishOnly` 自动继承）；删除配色从文档建议变为可执行拦截 |
| 1.9.1 | 2026-11-06 | 统一删除按钮配色口径：删除默认主色（`type="primary"` 或默认按钮样式），不得默认使用 `danger` 危险色；同容器已有主色「新增」时删除用默认/`text`；`ActionCell` 删除仍用 `confirm: true + confirmTitle`；确需红色（确认弹层主操作、不可恢复批量删除）先与用户确认；同步修正示例与反模式 28→29 条 |
| 1.9.0 | 2026-11-06 | 新增第八条红线「模板组件配套 UI 必须照抄官方示例，禁止自创」：模板扩展点（`titleExtra` / `titleActions` / `actionColumn` / `toolbarRightExtra`）必须先查 `docs/` 的「代码演示」并原样复用；月份选择器 = `CompanyDropdown` + `type="text"` + `slp-month-trigger`，操作列 = `ActionCell`；附可执行正例与 `text` 反例；反模式 27→28 条 |
| 1.8.0 | 2026-11-06 | 新增「包版本自检」（§〇，与 Skill 版本自检同批执行：比对项目声明 / 实际安装 / registry latest，落后或网络失败均静默不阻塞）；新增「列表页按钮布局纪律」：`titleActions` 只放帮助入口（「快速上手」），明确禁止放新增/导出/批量删除等业务按钮；业务按钮统一进 `toolbarActions`（主 → 次）与 `toolbarRightActions`（危险），同容器 8px 间距；`StatisticsListPage` 因无工具栏 props，业务按钮改走 `toolbarLeftExtra` / `toolbarRightExtra`；反模式 26→27 条 |
| 1.7.0 | 2026-11-04 | 版本基准同步至 `@donglegeyu/company-ui@1.2.47`（`CompanyChart` 图表组件族自 1.2.47 起提供）；基础组件清单 72→80，新增「图表 Charts」分组（`CompanyChart` + 7 个预设 Line/Area/Bar/GroupedBar/StackedBar/Pie/Donut，基于 AntV G2 5.x，内置品牌色板，禁止硬编码图表配色、预设优先） |
| 1.6.0 | 2026-11-04 | 版本基准同步至 `@donglegeyu/company-ui@1.2.45`（补 `DrawerFormTemplate`/`DrawerDetailTemplate`/`AiActionGuard` 自 1.2.44 起提供）；GitHub 源仓库补齐本地 1.3.0~1.5.0 演进（12 业务模板 / AiActionGuard 章节 / 反模式 17→26 条 / Token 色板对齐 antd 语义色）；FormPageTemplate 示例沿用 `FormValues` + AiFormChangeMeta 对齐版；AiActionGuard 示例补宿主回调 `checkPermission`/`onAudit` 定义（verify 关卡拦截） |
| 1.5.0 | 2026-11-02 | 新增 `AiActionGuard`（AI 动作执行闸门：allow/confirm/deny 默认策略、实时权限、写类幂等、固定字段审计）；业务模板表 11→12；反模式 23→26 条（AI 动作直连接口 / 权限结果缓存复用 / 未知动作默认放行）；新增「AI 动作执行闸门」小节 |
| 1.4.0 | 2026-10-30 | 新增 `DrawerDetailTemplate`（抽屉详情：640px、遮罩可关、顶部固定+内容区滚动+多 Tab）；宽度口径统一为 440（表单）/640（详情）两档，作废 520 上限说法；反模式 21→23 条；选型表「只读查看」改指 `DrawerDetailTemplate` |
| 1.2.0 | 2026-10-23 | 反模式 15→17 条（Tag preset 色板禁用 / 非必要不用标签）；校验器 v1.1.0 新增 `no-preset-tag-color`、`excessive-tags`；新增版本自检机制 |
| 1.1.0 | 2026-10-22 | 六条红线→七条（图标一律用内置图标键）；反模式 12→15 条；新增「九、生成后自动校验」章节（ai-lint.mjs，9 条规则）；AdminLayoutTemplate Props 口径源码级修正（businessMenus 唯一必填、底部默认「超级搜索」） |
| 1.0.0 | 2026-10-19 | 初版：六条红线、组件清单、令牌规范、数据契约、12 条反模式 |
