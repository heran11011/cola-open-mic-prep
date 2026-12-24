# Cola 开放麦 · 嘉宾选题挖掘与备课 Skill（`cola-open-mic-prep` v1.2.0）

> 报名 Cola 开放麦，不知道自己和 Cola 做过哪些值得讲的 Good Case、又怕做出干巴巴的纯文字 PPT？
> 安装本 Skill 后对 **Cola** 说一句「帮我看看我有哪些可以分享的」，无需自己封装 Skill，10 分钟轻松备好 **真实 Good Case 选题 → 7 页 Cola 开放麦实战美学 PPT（带真实对话气泡与成品展台）→ 主办方摘要 → 隐私自检清单**。

---

## 一键安装与上手

- **Cola Skill 商店页**：`https://colaskill.com/zh/cola-open-mic-prep/`
- **客户端一键安装**：`colaos://skills/install?slug=cola-open-mic-prep`
- **直接对话开跑**：
  > 「用 `cola-open-mic-prep` 帮我翻一下最近和你的聊天和项目记录，看看有哪些值得在开放麦分享的 Good Case，先问我授权范围再开始。」

---

## 最终产出 5 个标准文件

1. `01_候选选题Top3.md`：主动翻近期聊天/项目记录挖出的 3 个候选 Good Case 打分与防撞旧题判断
2. `02_开放麦分享提纲.md`：7 页精简结构（自然控在 10 分钟左右）
3. `03_开放麦演示PPT.html`：复刻 Cola 开放麦实战美学的 7 页离线交互演示页（内置官方小 Co 线稿、macOS 痛点窗、2×2 战绩四宫格、成品展示窗、真实 Cola 对话气泡与逐拍点亮）
4. `04_给主办方的报名摘要.md`：1 秒复制发给主办方排期（附选填「官方案例共创/代封装 Skill」勾项，嘉宾零负担）
5. `05_开播前60秒隐私与录屏自检清单.md`：按本次切屏场景定制的防社死清场单

---

## 演示 HTML 快捷键与直达链接

双击打开 `03_开放麦演示PPT.html`（或先双击 `examples/demo_guest_deck.html` 预览成稿效果）：

| 操作 | 功能 | 说明 |
| :---: | :--- | :--- |
| `←` / `→` 或 空格 | 翻页 / 分步点亮 | 第 04 页按 `→` 会逐拍点亮 `01 → 02 → 03` |
| `F` | 全屏放映 / 退出全屏 | 共享屏幕时建议全屏 |
| `G` 或 `ESC` | 展开 / 收起全页总览 | 问答环节一键跳回任意页 |
| `N` | 开关演讲者提词备注 | 彩排参考用，**默认关闭**防投屏穿帮 |
| `#3` 或 `#slide=3` | URL 直达指定页 | 方便单页预览或无头浏览器逐页截图验收 |

---

## 目录结构

```text
cola-open-mic-prep/
├── SKILL.md                                # Cola 读取执行的主指令（v1.2.0）
├── README.md                               # 本使用说明
├── LICENSE                                 # MIT 开源许可
├── references/
│   ├── ep2_benchmarks.md                   # 第二期 4 位真实标杆嘉宾 Good Case 拆解
│   └── privacy_and_stage_checklist.md      # 开播前 60 秒隐私与录屏自检母版
├── assets/
│   ├── template_open_mic_deck.html         # Cola 开放麦实战美学 7 页演示母版
│   ├── cola-lockup-orange.svg              # 官方品牌橙横版 Logo 原稿
│   ├── cola-lockup-white.svg               # 官方纯白横版 Logo 原稿
│   ├── co-outline.svg                      # 官方小 Co 线稿母版（原比例严禁变形）
│   └── author-avatar.jpg                   # 作者头像资源
└── examples/
    ├── demo_guest_deck.html                # 完整 7 页示例成稿（如何做一个爆款短视频）
    └── demo_host_summary.md                # 示例主办方分享摘要
```

---

> 隐私说明：本 Skill 的扫描与生成全部在用户本地工作区完成，不会自动上传或公开任何个人项目数据。
