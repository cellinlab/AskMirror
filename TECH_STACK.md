# AskMirror Tech Stack

AskMirror 第一版目标是：

> 轻量、本地优先、纯前端、可克隆即运行、可扩展问题包。

它不是重型 SaaS，也不是必须联网的 AI 应用。

第一版应该优先保证：

- 本地可运行
- 无后端依赖
- 数据保存在浏览器本地
- 问题包可导入导出
- 回答记录可导出
- OBS 可用
- 摄像头模式可用
- 音频包可选
- 后续方便扩展 AI 生成问题

## Recommended Stack

### Frontend

推荐：

- React
- Vite
- TypeScript

原因：

- 足够轻量
- 启动快
- 生态成熟
- 适合开源项目
- 适合做多页面状态工具
- 适合后续扩展 OBS 页面、摄像头页面、管理页面

### UI

推荐：

- Tailwind CSS
- shadcn/ui 可选

原则：

- Tailwind 负责快速构建干净界面。
- shadcn/ui 可用于按钮、弹窗、Tabs、表单等基础组件。
- 项目早期不要引入太重的 UI 框架。

### Routing

推荐：

- React Router

建议页面：

- `/` 主控制台
- `/live` 直播问题页
- `/overlay` OBS 透明叠加页
- `/camera` 摄像头自我访谈页
- `/packs` 问题包管理页
- `/archive` 回答记录页
- `/settings` 设置页

### State Management

推荐：

- Zustand

原因：

- 轻量
- 简单
- 适合本地工具
- 不需要引入复杂状态管理框架

### Local Storage

推荐优先级：

1. IndexedDB
2. localStorage
3. 文件导入导出

建议：

- 回答记录、问题状态、问题包数据，优先使用 IndexedDB。
- 简单设置项可以使用 localStorage。
- 所有核心数据都应该支持 JSON 导出，避免被锁死在浏览器里。

原则：

> 浏览器本地存储只是默认保存方式，导出文件才是用户真正拥有数据的方式。

### Camera

推荐：

- Browser MediaDevices API

用途：

- 摄像头预览
- 自我访谈模式
- 录制前练习
- 类似「镜子 + 问题卡片」的体验

注意：

- 摄像头默认只做本地预览
- 不上传视频
- 不默认录制
- 用户需要主动授权浏览器摄像头权限

### Overlay

推荐：

- 独立 `/overlay` 页面
- 透明背景
- 极简问题卡片
- 适配 OBS Browser Source

原则：

- 页面要轻
- 不依赖复杂交互
- 可通过 URL 参数控制样式
- 背景支持透明

### Audio and TTS

第一版支持两类方式。

#### Browser TTS

推荐：

- Web Speech API

特点：

- 无需额外服务
- 浏览器直接播放
- 适合轻量版本

限制：

- 不同浏览器效果不同
- 声音质量不可控
- 不适合追求高质量音色的用户

#### Local Audio Packs

推荐：

- 用户提供本地音频文件
- 问题通过 `audioId` 或 `audioPath` 关联音频
- 切换问题时自动播放对应音频

适合：

- 预生成问题语音
- 做直播问答节目感
- 使用固定采访官声音
- 离线播放

## File Formats

推荐支持：

- JSON
- Markdown
- CSV

### JSON

用于：

- 问题包
- 回答记录
- 音频映射
- 项目备份
- 后续导入恢复

### Markdown

用于：

- 个人档案导出
- 回答整理
- Obsidian / Logseq / Notion 迁移
- 发布长文素材

### CSV

用于：

- 表格整理
- 数据分析
- 进度统计
- 批量编辑问题

## Suggested Source Structure

```txt
src/
  app/
    router.tsx
    providers.tsx
  data/
    default-pack.json
  features/
    archive/
    camera/
    dashboard/
    live/
    overlay/
    packs/
    settings/
  lib/
    export/
    import/
    storage/
    tts/
  store/
    useAskMirrorStore.ts
  types/
    question.ts
    answer.ts
    pack.ts
```

## Project Pages

### Home / Dashboard

首页展示：

- 当前问题
- 上一个 / 下一个 / 随机
- 回答输入框
- 标记已回答
- 收藏
- 跳过
- 当前路径进度

### Live Mode

直播模式展示：

- 大字号当前问题
- 简单控制按钮
- 自动播放语音开关
- 适合主播边看边回答

### Overlay Mode

透明叠加模式展示：

- 只显示当前问题
- 可透明背景
- 可调字体大小
- 可调位置
- 适配 OBS

### Camera Mode

摄像头模式展示：

- 摄像头画面
- 问题卡片
- 上一个 / 下一个 / 随机
- 可选回答输入
- 可选音频播放

### Question Packs

问题包管理展示：

- 当前启用问题包
- 导入问题包
- 导出问题包
- 查看路径和阶段
- 查看问题数量

### Archive

回答档案展示：

- 已回答问题
- 回答内容
- 回答时间
- 按路径筛选
- 按标签筛选
- 导出 Markdown / JSON / CSV

### Settings

设置页包含：

- 主题
- 语言
- TTS 开关
- 自动播放音频
- 默认回答模式
- 默认问题深度
- 数据导入导出
- 清空本地数据

## Initialization Requirements

初始化仓库时，请优先保证：

1. 项目可以本地启动
2. 不需要后端
3. 默认问题包可用
4. 浏览器本地能保存回答
5. 支持导入问题包
6. 支持导出回答记录
7. 有直播显示页
8. 有透明叠加页
9. 有摄像头自我访谈页
10. 代码结构方便后续扩展问题包、音频包和 AI 问题生成

## References

实现时优先查阅官方文档或标准能力：

- Vite 官方文档
- React 官方文档
- TypeScript 官方文档
- Tailwind CSS 官方文档
- React Router 官方文档
- Zustand 官方文档
- MDN Web Speech API
- MDN MediaDevices getUserMedia
- MDN IndexedDB
- OBS Browser Source 使用说明
- File API / Blob / Object URL 相关文档

## Project Boundary

AskMirror 第一版不是一个 AI 平台。

它是一个本地优先的问题系统。

AI 可以用来生成问题，但不是运行 AskMirror 的必要条件。没有 AI API，AskMirror 也应该可以正常使用。

最小闭环是：

> 问题包导入 -> 问题展示 -> 用户回答 -> 本地保存 -> 数据导出。

只要这个闭环稳定，项目就是成立的。
