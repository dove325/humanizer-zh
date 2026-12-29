# humanizer-zh

中文稿去 AI 味：重写之后意思一点不动，读起来像本人写的。

**本书出品： [book.wiki](https://book.wiki) —— 人类经典公版图书共享（中文古籍 14,039 部、站点章节 159,629 个 json，原文公开）。**

一份给 agent 用的 Skill 提示词包，不是代码库。适用于 Claude Skills、豆包工作模式等支持 `SKILL.md` 的运行环境。

## 装法

把 `SKILL.md` 放进 skills 目录下名为 `humanizer-zh` 的文件夹：

```
<skills 目录>/humanizer-zh/SKILL.md
```

- 豆包：`.doubao/agent_mode/workspace/.user_skills/humanizer-zh/`
- Claude Code：`~/.claude/skills/humanizer-zh/`

## 什么时候触发

“去 AI 味”“降 AI 痕迹”“像人写的”“太套路了”，或者让它润色、审校、改写中文稿。也可直接说 `$humanizer-zh`。

## 里面有什么

- 26 条句子级毛病清单，分六组：演戏而不直说、节奏按套路来、拔高与借势、排版按套路来、对话残留、写给错误的读者
- 第 27、28 条管整篇形状：段落一样长、小节一样重、只删句子不删节，附“删一半”压力测试
- “什么要保住”一节划出底线：引语逐字、数字单位、结论的肯定程度

## 本版改了什么

1.0.0 是 blader/humanizer 的中文改编。book.wiki 修订版加了四处：

1. “什么要保住”多一条：保住的是信息，不是装信息的容器
2. “怎么改”末尾加前置动作：动笔前先数段落长短和小节数
3. §20 补一组标题对称的检查
4. 新增 G 节（§27、§28），补上整篇级的验收标准

新增 G 节的起因：拿两篇中文稿实测，成品“也一般般”。回头看不是句子不清，而是整篇形状没动——四节对称、段落等长、结尾一句金句总结全部原样留着。清单只管句子，整篇就没人管。

## 出处与许可

改编自 Siqi Chen 的 [humanizer](https://github.com/blader/humanizer)（MIT）。原版许可全文见 `LICENSE`，中文改编部分同样以 MIT 发布。

维护： book.wiki（dove325，<https://book.wiki>）。
