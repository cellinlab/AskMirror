# AskMirror Target Requirements

本文档定义 AskMirror 初始化阶段的目标要求、MVP 范围、页面能力、数据结构和验收标准。

## 1. Scope

AskMirror v0.1 是一个本地优先、纯前端、自我访谈和直播问题提示工具。

产品目标有两层：

- 第一层：作为直播防冷场工具，没人提问时能持续提供问题，让主播点「下一个问题」就能继续聊下去。
- 第二层：作为长期数字备份系统，通过问题持续采集用户的经历、观点、技术栈、价值观和判断方式，形成可回放、可检索、可导出的个人档案。

必须满足：

- 用户可以本地启动项目
- 用户无需注册、无需后端、无需 AI API
- 默认问题包开箱可用
- 用户可以查看、切换、随机抽取问题
- 用户可以保存回答和问题状态
- 用户可以导入问题包
- 用户可以导出回答记录
- 用户可以打开直播页、透明叠加页和摄像头页

## 2. Functional Requirements

### 2.1 Question Browsing

- 展示当前问题文本、所属路径、阶段、标签和隐私等级。
- 支持上一个问题、下一个问题、随机问题。
- 支持从全部问题、指定路径、未回答问题、收藏问题中随机抽取。
- 当前问题切换后，页面状态应同步到全局状态，供 `/overlay` 和 `/camera` 页面读取。

### 2.2 Answer Recording

- 用户可以为当前问题输入回答。
- 用户可以保存回答到浏览器本地。
- 同一问题允许多次回答，默认展示最近一次回答。
- 每次回答记录应包含问题快照，避免问题包更新后历史记录失真。
- 用户可以修改最近一次回答。

### 2.3 Question Status

每个问题至少支持以下状态：

- `unanswered`
- `answered`
- `skipped`
- `favorite`
- `later`

状态要求：

- `answered` 与回答记录关联。
- `favorite` 应作为可叠加标记，不应阻止其他状态。
- `skipped` 和 `later` 可以被重新改回 `unanswered`。

### 2.4 Question Pack Import

- 支持导入 JSON 问题包。
- 导入前校验问题包基础字段。
- 导入失败时给出可理解的错误提示。
- 导入成功后，用户可以切换到新问题包。
- 问题包中的未知字段应尽量保留，方便未来扩展。

### 2.5 Answer Export

- 支持导出回答记录 JSON。
- JSON 中应包含回答、问题快照、问题状态、导出时间和数据版本。
- v0.1 可以先实现 JSON 导出，Markdown 和 CSV 可作为 v0.2 目标。

### 2.6 Live Mode

- `/live` 页面展示大字号当前问题。
- 提供简单的上一题、下一题、随机、收藏、跳过、已回答控制。
- 界面适合直播时快速扫读，不应堆叠复杂表单。

### 2.7 Overlay Mode

- `/overlay` 页面只显示当前问题。
- 背景应支持透明。
- 页面应适配 OBS Browser Source。
- 支持通过 URL 参数调整字号、宽度、对齐、位置和主题。
- 不应依赖复杂交互。

建议 URL 参数：

- `fontSize`
- `position`
- `align`
- `theme`
- `showPath`
- `transparent`

### 2.8 Camera Mode

- `/camera` 页面通过 Browser MediaDevices API 请求摄像头权限。
- 摄像头画面只在本地预览，不上传、不默认录制。
- 页面应在摄像头画面上展示当前问题卡片。
- 摄像头不可用或用户拒绝权限时，应显示降级提示，并保留问题回答能力。

### 2.9 Archive

- `/archive` 页面展示已保存回答。
- 支持按路径、标签、时间、问题状态进行基础筛选。
- v0.1 至少需要能查看回答记录和触发 JSON 导出。

### 2.10 Settings

- 设置项保存在本地。
- 至少包含默认回答模式、主题、TTS 开关、自动播放音频开关、数据导入导出入口。
- 清空本地数据必须有二次确认。

## 3. Data Requirements

### 3.1 Question Pack

```ts
type QuestionPack = {
  id: string
  name: string
  description?: string
  version: string
  author?: string
  language: string
  targetUsers?: string[]
  scenes?: string[]
  paths: QuestionPath[]
  questions: Question[]
  createdAt?: string
  updatedAt?: string
}
```

### 3.2 Question Path

```ts
type QuestionPath = {
  id: string
  name: string
  description?: string
  stages: QuestionStage[]
}
```

### 3.3 Question Stage

```ts
type QuestionStage = {
  id: string
  name: string
  description?: string
  order: number
}
```

### 3.4 Question

```ts
type Question = {
  id: string
  text: string
  pathId: string
  stageId?: string
  depth: "light" | "medium" | "deep"
  privacy: "public" | "personal" | "sensitive"
  scenes?: string[]
  tags?: string[]
  audioId?: string
  followUpEnabled?: boolean
}
```

### 3.5 Answer Record

```ts
type AnswerRecord = {
  answerId: string
  questionId: string
  questionText: string
  answerText: string
  answeredAt: string
  updatedAt?: string
  duration?: number
  source: "dashboard" | "live" | "camera" | "overlay"
  mode: "path" | "shuffle"
  tags?: string[]
  exported?: boolean
}
```

### 3.6 Question State

```ts
type QuestionState = {
  questionId: string
  status: "unanswered" | "answered" | "skipped" | "later"
  favorite: boolean
  lastAnswerId?: string
  updatedAt: string
}
```

## 4. Default Question Atlas

默认问题路径：

- Presence / 在场热身
- Identity / 身份画像
- Origin / 成长来源
- Experience / 生命经历
- Skill / 技能实践
- Creation / 创作表达
- Value / 价值判断
- Relationship / 关系协作
- Future / 未来方向
- Public Q&A / 公开问答
- Reflection / 复盘沉淀

v0.1 的默认问题包不需要很大，但每条路径应至少包含可演示的问题，确保路径、随机、收藏、回答和导出流程都能验证。

## 5. Import and Export Formats

### v0.1 Required

- Question pack JSON import
- Answer records JSON export
- Local backup JSON export

### v0.2 Candidate

- Markdown archive export
- CSV export
- Markdown question list import
- Local audio mapping import

## 6. Safety Requirements

默认问题应适合公开场景。

应避免直接询问：

- 具体收入
- 具体存款
- 家庭住址
- 身份证件
- 真实姓名
- 私密关系细节
- 医疗病史
- 创伤经历细节
- 政治身份
- 宗教身份
- 性取向
- 未公开的公司机密

如果话题可能敏感，问题应更模糊、更低压力、更可跳过。

## 7. Non-Functional Requirements

- 本地优先：核心数据默认保存在浏览器本地。
- 可导出：所有核心用户数据都必须能导出。
- 可离线：基础功能不依赖网络请求。
- 轻量：第一版不引入后端和复杂服务。
- 可扩展：问题包、音频包、TTS、AI 生成问题都应能在后续自然接入。
- 可恢复：导出的 JSON 应能作为未来恢复数据的基础。
- 可访问：主要控制按钮应有清晰文本或 aria label。

## 8. Acceptance Criteria

v0.1 完成时，应可以验证以下流程：

1. 本地安装依赖并启动前端服务。
2. 打开 `/` 后看到默认问题包中的当前问题。
3. 点击上一个、下一个、随机后问题正确切换。
4. 输入回答并保存后，刷新页面仍能看到回答记录。
5. 标记跳过、稍后、收藏后，刷新页面状态仍保留。
6. 导入合法 JSON 问题包后，可以浏览新问题。
7. 导入非法 JSON 时，页面显示错误提示且不破坏已有数据。
8. 导出回答记录后，文件包含已保存回答和问题快照。
9. 打开 `/live` 后可以使用大字号问题展示和基础控制。
10. 打开 `/overlay` 后背景透明，只显示当前问题。
11. 打开 `/camera` 后可以请求摄像头权限并显示本地预览。
12. 拒绝摄像头权限时，页面仍可显示问题并允许回答。

## 9. Release Milestones

### v0.1

- React + Vite + TypeScript 初始化
- 默认问题包
- 问题浏览
- 上一个 / 下一个 / 随机
- 本地保存问题状态
- 回答文本保存
- JSON 导入导出
- 简单透明 overlay 页面
- 简单 camera 页面

### v0.2

- OBS 页面优化
- TTS 开关
- 本地语音包关联
- 快捷键控制
- 问题收藏
- 问题跳过
- Markdown 导出

### v0.3

- 路径进度
- 阶段解锁
- 回答历史
- 连续回答统计
- 重答问题
- 个人档案导出

### v0.4

- 问题包模板
- 问题包生成提示词
- 多问题包切换
- 问题包合并
- 音频包映射
- 社群自定义问题包
