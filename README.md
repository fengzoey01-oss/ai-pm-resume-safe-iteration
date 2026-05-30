# ai-pm-resume-safe-iteration

一个面向 AI 产品经理求职场景的简历改写 skill。

它不是普通的“润色简历”工具，而是把**版本管理**和**背调风险控制**也一起考虑进去。

## 它解决什么问题

很多简历改写任务真正棘手的地方，不只是写得好不好，而是：

- 改完会不会覆盖原稿
- 多个版本怎么融合
- 老师建议和现有版本怎么合并
- title、公司、客户数、金额这些写法会不会有背调风险

这个 skill 的默认动作就是：

- `另存一版`
- 合并多来源版本
- 对高风险表述做降级或标记 `【待确认】`

## 最短用法

```text
用 $ai-pm-resume-safe-iteration 根据老师建议改这一版，另存一版
```

也可以这样说：

```text
用 $ai-pm-resume-safe-iteration 结合这个版本改，另存一版
用 $ai-pm-resume-safe-iteration 帮我把这版简历改得更稳一点
```

## 适合谁

- AI 产品经理求职者
- 有多个简历版本在并行迭代的人
- 想优化表达但又担心背调风险的人

## 仓库结构

```text
.
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 安装方式

复制到你的 Codex skills 目录：

```text
~/.codex/skills/ai-pm-resume-safe-iteration
```

然后重启 Codex。
