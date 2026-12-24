# Cola 开放麦 · 嘉宾选题挖掘与备课 Skill（`cola-open-mic-prep` v1.1.0）

> 报名 Cola 开放麦，不知道自己和 Cola 做过哪些值得讲的 Good Case、又怕一上台讲成半小时流水账？
> 安装本 Skill 后对 **Cola** 说一句「帮我看看我有哪些可以分享的」，无需自己封装 Skill，10 分钟轻松备好 **真实 Good Case 选题 → 6 页开放麦风格演示 PPT → 主办方报名摘要 → 开播前隐私清场清单**。

---

## 一键安装与上手

- **Cola Skill 商店页**：`https://colaskill.com/zh/cola-open-mic-prep/`
- **客户端一键安装**：`colaos://skills/install?slug=cola-open-mic-prep`
- **直接对话开跑**：安装后对 Cola 说：
  > 「用 `cola-open-mic-prep` 帮我翻一下最近和你的协作里有哪些值得在开放麦分享的 Good Case，先问我授权范围再开始。」

---

## 3 步轻松备课

1. **Step 1 · 零窥私主动捞 Good Case**
   - 一句授权后，优先检索你和她（Cola）近期的历史对话主题、心迹与工作区产出（自动跳过密钥、隐私明细与敏感私聊），把你自己都快忘掉的好作品捞出 **Top 3** 供单选；也支持拖文件夹或随口聊 2 件小事。
2. **Step 2 · 压成 6 页精简结构（自然控在 10 分钟左右）**
   - `01 封面` → `02 先看成品 / 现场演示` → `03 以前怎么卡住的` → `04 怎么用 Cola 跑出来的` → `05 最真实的 1 个翻车与转折` → `06 一句话心法 & 致谢`，从源头防啰嗦。
   - **嘉宾零负担**：只需真实分享与演示 1 个好案例，不要求自己封装 Skill。
3. **Step 3 · 一键生成上台 3 件套**
   - `02_开放麦演示PPT.html`：Cola 开放麦专属 6 页离线演示页（封面带官方小 Co 线稿、底部胶囊圆点进度条、流程页支持 `→` 逐拍点亮）；
   - `00_给主办方的报名摘要.md`：1 秒复制发给主办方排期（附「是否愿意授权官方会后代整理案例/Skill」选填勾项）；
   - `03_开播前60秒隐私与录屏自检清单.md`：按本次切屏场景定制的防社死清场清单。

---

## 演示 HTML 快捷键（极简零负担）

双击打开生成的 `02_开放麦演示PPT.html`（或先看 `examples/demo_guest_deck.html` 预览成稿效果）：

| 快捷键 | 功能 | 说明 |
| :---: | :--- | :--- |
| `←` / `→` 或 空格 | 翻页 / 分步点亮 | 第 04 页按 `→` 会逐拍点亮 3 个步骤 |
| `F` | 全屏放映 / 退出全屏 | 共享屏幕时建议全屏 |
| `G` 或 `ESC` | 展开 / 收起全页总览 | 问答环节一键跳回任意页 |
| `N` | 开关演讲者提词备注 | 彩排参考用，**默认关闭**防投屏穿帮 |

---

## 目录结构

```text
cola-open-mic-prep/
├── SKILL.md                                # Cola 读取执行的主指令
├── README.md                               # 本使用说明
├── LICENSE                                 # MIT 开源许可
├── references/
│   ├── ep2_benchmarks.md                   # 第二期 4 位真实标杆嘉宾 Good Case 拆解
│   └── privacy_and_stage_checklist.md      # 开播前 60 秒隐私与录屏自检母版
├── assets/
│   ├── template_open_mic_deck.html         # Cola 开放麦专属 6 页演示母版
│   ├── cola-lockup-orange.svg              # 官方品牌橙横版 Logo 原稿
│   ├── cola-lockup-white.svg               # 官方纯白横版 Logo 原稿
│   ├── co-outline.svg                      # 官方小 Co 线稿母版（原比例严禁变形）
│   └── author-avatar.jpg                   # 作者头像资源
└── examples/
    ├── demo_guest_deck.html                # 完整 6 页示例成稿（爆款短视频 4 步闭环）
    └── demo_host_summary.md                # 示例主办方分享摘要
```

---

> 隐私说明：本 Skill 的扫描与生成全部在用户本地工作区完成，不会自动上传或公开任何个人项目数据。
