# Think With Me · 陪我一起想

![Think With Me · 陪我一起想](assets/cover.png)

Terry Lab · v1.0 · [MIT](LICENSE) · [English](#english)

**我不需要先想清楚一切，才可以开始。**

*I don't have to know exactly what I want to start figuring it out.*

类似的 Skill 可能早就有人做过了，搞不好几年前就有了。只是你可能跟我一样，之前压根不知道有这回事。

我最近才发现，原来 AI 还可以这样用。所以我把自己用得顺手的这一版整理出来，带给你们。希望能帮到你们。

### 我为什么做它

以前我最怕 AI 问我「那你具体想怎么改？」我要是说得出来，早就说了。🤣

有一次我和 AI 做动画，看到第一张图，我只能说「感觉还差点意思」。再看一遍喜欢的视频，我才注意到镜头忽远忽近，还会突然切去看另一个人的反应。于是我们保留角色，先剪了十秒。看到出租车飘起来，计价器却还在跳，我才知道，这就是我要的感觉。

这个 Skill 做的事很简单。你说不清时，它先帮你找一个能看出差别的小例子。你已经说清楚时，它就直接做。

### 现在就能试

刚接触 AI、一直只用它聊天，或者有个副业想法还没头绪？把下面这段复制到聊天框，最后加上你自己的想法。

```text
陪我一起想。我可能只有几个零散的念头。先从我说过的话和相关材料里理解我想实现什么，分清目标和做法。简单明确的事直接做。如果我说差点意思，保留我喜欢的部分，先给我看一个能判断差别的小例子。只问真正会改变方向的问题，必要时给两三个选择和你的建议。发现更省事的办法或我想错的地方，直接告诉我。大批量或高成本的事先小规模验证。说好只聊就先别动手，说好只试一个就做到一个为止。

我想做的事是……
```

这段是聊天用的简版，只在当前对话中提供指导。无需安装。

### 安装到本地 Codex

1. 打开 [SKILL.md](think-with-me/SKILL.md)，保存原始文件，保留开头的两段 `---` 分隔线。
2. 在个人主目录下创建 `.agents/skills/think-with-me/`，把文件放进去。只想给一个项目用，也可以放在该项目的 `.agents/skills/think-with-me/` 下。选一处即可。
3. 在 Codex 中选择 `$think-with-me`，接着用平常说话的方式描述你的想法。

> $think-with-me 我想试试用 AI 做副业，每天只有半小时。先陪我找一个周末就能验证的想法，别花钱，别注册账号。

这个版本只有文字指令，不附带脚本。实际可用的工具和上下文由你使用的应用决定。它不能增加额度，也不保证省钱或赚钱。

[Codex 官方安装说明](https://developers.openai.com/codex/skills/)

### 三种用法

| 你可以这样说 | 你可以期待什么 |
| --- | --- |
| 这段开头太像广告，结尾我喜欢。 | 保留结尾，拿两句不同的开头给你比较。 |
| 我想做一套课程，先聊聊值不值得做。 | 先讨论谁会需要、怎么验证，暂时不制作整套课。 |
| 这句话帮我翻成英文。 | 直接给译文。 |

### 40 道题，开了 Skill 会更好吗？

这次单轮对照里，原生模型达标 40 题，启用 Skill 后达标 39 题。第 3 题要求按原顺序去重，启用 Skill 的回答多留了一个 7。一次失误还无法确定原因。

按回答的实际帮助程度，一位 AI 评审盲评后认为 Skill 在 5 题上更好，32 题持平，原生模型在 3 题上更好。这轮测试没有验证多轮合作能否减少返工。

[下载 40 题对照报告](tests/Think-With-Me-40.html)（在 GitHub 点击 **Download raw file**，用浏览器打开后可逐题展开。）

灵感来自 [Lauren Tan（@poteto）分享的创作经历](https://x.com/poteto/status/2119313621188849806)。如果你试过，欢迎告诉我哪一次它问多了，或者哪一次它终于听懂了你说的「差点意思」。

---

## English

**Bring the half-formed idea.** You can say “something feels off” without knowing the technical term. The assistant can show a small example, keep what you liked, and help you decide what to change. Clear requests get a direct answer.

Similar skills may have been around for years. I only recently found out I could work this way. If this is new to you too, I hope my version helps.

**Try it in a chat**

```text
Think with me. Use the context you have to work out my goal and distinguish it from the method I suggested. Do simple tasks directly. If I can't explain what's off, preserve what I liked and show a small example that makes the difference visible. Ask only questions that change the direction. Give me your honest recommendation, including simpler or cheaper options. Test one representative sample before costly work. Respect the scope if I only asked to talk or try one example.

Here's my rough idea…
```

**Local Codex setup** — Save [SKILL.md](think-with-me/SKILL.md) under `$HOME/.agents/skills/think-with-me/` or in your project's `.agents/skills/think-with-me/` directory. Try `$think-with-me I like the character but something feels off. Help me find out what before we redraw it.`

The full instructions are in Chinese. Ask in your preferred language. This is an instruction-only skill. It adds no tools or credits.

### What happened in 40 single-turn tests?

The baseline met the criteria on 40/40 prompts. With the skill enabled, it met them on 39/40, leaving a duplicate in question 3. A single blind AI reviewer preferred the skill on 5 answers and the baseline on 3, with 32 ties. This trial did not measure how much revision a multi-turn project needs.

[Read the full comparison in Chinese](tests/Think-With-Me-40.html). Select **Download raw file** on GitHub and open it in a browser to expand each pair.

Inspired by [Lauren Tan (@poteto)](https://x.com/poteto/status/2119313621188849806). Released by Terry Lab under the [MIT License](LICENSE).
