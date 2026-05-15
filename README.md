# AskMirror

> A mirror made of questions.  
> A lightweight, local-first, long-term AI self-interview system.

[简体中文](./README.zh-CN.md) | [Vision](./specs/VISION.md) | [Requirements](./specs/REQUIREMENTS.md) | [Tech Stack](./TECH_STACK.md)

AskMirror is a long-term self-interview tool for creators, streamers, podcasters, indie hackers, and anyone who wants to express, reflect, and archive themselves through questions.

It starts with a simple problem:

> What if no one asks questions during a livestream?

On the practical layer, AskMirror is a livestream tool: when no one asks questions, AI can ask on behalf of the audience. The streamer only needs to click "next question" and keep talking.

On the more imaginative layer, AskMirror is a form of digital self-backup. Through a series of questions, it slowly gathers a person's experiences, opinions, technical stack, values, and ways of making judgments, turning them into a personal archive that can be replayed, searched, and eventually used as training material.

A person does not understand themselves by thinking in isolation. A person sees themselves through repeated responses to the world, to questions, and to other people. AskMirror is built to keep those responses happening, and to preserve them with care.

## What Is AskMirror?

AskMirror is:

- an AI question engine
- a live question cue tool
- a long-term self-interview system
- a local personal archive
- an extensible question pack framework

By default, AskMirror is a pure frontend project:

- runs locally
- works in the browser
- stores data in the browser
- supports question import
- supports answer export
- supports optional local audio packs
- can be used as a transparent OBS overlay

## Two Layers

### 1. A Practical Livestream Tool

AskMirror helps solve the awkward silence that appears when a livestream has no questions. It continuously offers prompts so the host can keep speaking without preparing a full script.

The core action is intentionally simple:

> click next question -> answer aloud -> keep going

### 2. A Digital Self-Backup System

Over time, questions become a way to collect and preserve a person's living context: memories, decisions, tools, habits, values, stories, and judgment patterns.

AskMirror does not try to define a person with a static profile. It helps a person build an archive through repeated answers.

## Philosophy

AskMirror is based on a simple belief:

> We do not see ourselves clearly through empty introspection alone. We discover ourselves by responding to the world.

Every answer is a small trace of how someone thinks, chooses, feels, builds, refuses, remembers, and changes. If these traces are saved over time, they become more than content. They become a living archive.

## Core Use Cases

### Livestream Anti-Silence

When there are no audience questions, AskMirror provides prompts for new streamers, community open mics, Build in Public sessions, creator livestreams, and project review streams.

### Camera Self-Interview

Users can turn on the camera, see themselves on screen, and answer the current question. This is useful for self-review, podcast rehearsal, video recording, expression training, and personal interview-style journaling.

### OBS Transparent Overlay

AskMirror provides a minimal transparent page that only displays the current question. The page can be added to OBS as a Browser Source for live question display, private streamer prompts, audience-facing question cards, or lightweight teleprompting.

### Long-Term Question Map

AskMirror is not a one-time list. It organizes questions into paths and stages. Every answer can be saved, and every question can be skipped, favorited, answered again, or archived.

### Local Personal Archive

Answered questions and user responses are stored locally by default. Data should be exportable as Markdown, JSON, CSV, personal archive backups, content material, or raw knowledge base material for AI persona systems.

## MVP Scope

The first version should stay small and useful:

- local startup
- pure frontend app
- default question pack
- question list display
- previous / next / random question controls
- mark as answered
- mark as skipped
- favorite question
- save answer records locally
- import question pack
- export answer records
- transparent question display page
- camera self-interview page

Optional early enhancements:

- browser TTS
- local audio pack playback
- progress statistics
- path completion
- simple theme switching
- OBS-specific layout
- Markdown export
- JSON import and export

Not included initially:

- user accounts
- cloud sync
- backend service
- payment system
- multi-user collaboration
- complex permission system
- online question marketplace
- mandatory AI provider integration

## Planned App Structure

The first implementation should prioritize these routes:

- `/` dashboard and main question console
- `/live` livestream question page
- `/overlay` transparent OBS overlay
- `/camera` camera self-interview page
- `/packs` question pack management
- `/archive` answer archive
- `/settings` local settings and data controls

## Local-First Principle

AskMirror is not an AI platform in its first version. AI may help generate questions, but no AI API should be required to run the app.

The minimum product loop is:

> question pack import -> question display -> user answer -> local save -> data export

As long as this loop is stable, the project is valid.

## Development Status

This repository is currently initialized with project documentation and target specs. The application scaffold should follow the requirements in:

- [specs/VISION.md](./specs/VISION.md)
- [specs/REQUIREMENTS.md](./specs/REQUIREMENTS.md)
- [TECH_STACK.md](./TECH_STACK.md)

## 联系我

👋 Hi，我是 Cell 细胞。可以扫码加我微信，备注 **Github** 就行。

我正在做订阅制真人秀 **造物矩阵·BIP**：👉 [zwjz.flowus.cn](https://zwjz.flowus.cn)，欢迎订阅。

更多信息：👉 [Cell 的个人说明书](https://chaojizhizao.feishu.cn/wiki/Gbm8wMdS1itpk7kIVRlcN2WCnw)

<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="./public/wetouch/wechat.webp" alt="Cell 细胞微信二维码" width="200"><br>
      <p align="center">扫码加微信</p>
    </td>
    <td align="center" width="33%">
      <img src="./public/wetouch/wechat-channels.webp" alt="Cell 细胞微信视频号二维码" width="200"><br>
      <p align="center">视频号</p>
    </td>
    <td align="center" width="33%">
      <img src="./public/wetouch/wechat-official.webp" alt="Cell 细胞微信公众号二维码" width="200"><br>
      <p align="center">公众号</p>
    </td>
  </tr>
</table>

## 赞助

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./public/sponsor/zfb.webp" alt="支付宝二维码" width="200"><br>
      <p align="center">支付宝</p>
    </td>
    <td align="center" width="50%">
      <img src="./public/sponsor/wx.webp" alt="微信赞赏二维码" width="200"><br>
      <p align="center">微信赞赏</p>
    </td>
  </tr>
</table>

## License

MIT
