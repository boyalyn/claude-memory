---
name: project-ai-governance-essay
description: 用户自己的 AI 治理想法（2026-11-16 起）：拟合人类语料、问责、AI 风险三角（conflict）、technical vs non-technical control；LinkedIn 文章、可能投期刊/会议
metadata:
  type: project
  source: claude.ai chat（2026-12-11 导入）
---
来源：claude.ai chat 的记忆，2026-12-11 导入。下面都是**用户自己的观点和思考过程**，按日期记录，不是经过检验的结论（见 [[feedback-no-judgments-in-memory]]）。背景见 [[user-career]]。

**产出计划**：据此写 LinkedIn 文章（2026-11 起）；也考虑投期刊 / 会议，可能加实验。

**2026-11-16**
- 训练 AI 本质是拟合人类语料的分布，用的时候却幻想它能独立思考并据此建应用，治理问题随之而来。AI 说出 improper 的内容无法避免，因为人也会。
- 引申：
  - 可以衡量人类犯错的概率，给 AI 一个量化参考。
  - 人类有完善的法律约束 misconduct；如果 AI 接近人类智慧，现在的治理投入远远不够。
  - 人会害怕，惩罚因此成为自律的工具，并演变出责任体系；AI 不会害怕。
  - 终极问题：人类是否真的有独立思考的能力（参见 [[feedback-operationalize-not-mystify]]）。

**2026-11-22**
- AI 风险三角：AI、有能力干预的人（含部署方、攻击者）、没能力干预但受影响的人，三者之间的 misalignment。更适合叫 conflict。
- 工程可靠性归工程团队负责；治理只考虑可能怎么失败、失败了怎么治理。
- MSD 内部的共识：control 分 technical 和 non-technical 两类。
- 想法的来源：人类个体也混乱、矛盾，但整体建立了文明（受京都寺庙、鸟居启发，见 [[project-japan-trip-2026-11]]）。风险与治理是集体问题，关键在关系。

**2026-11-23**
- reliability 不是 risk 的全部。个体自己承担后果的事不需要治理；需要治理的是别人替个体承担的那部分（用户想找这方面的文献）。
- 最 tricky 的一点：人能担责，AI 不能。这比"AI 不会害怕"更有说服力。
- 文章主线：
  1. 人类靠验证机制（数学、法律）和问责机制建立文明。
  2. 对 AI 的验证分 probabilistic 和 deterministic 两种，对应 technical control。
  3. 问责对 AI 不 work，所以治理要建在关系上，对应 non-technical / policy control。
  4. 风险三角主要解决"AI 不能被问责"的问题。
- AI 风险本质上是人的风险；治理的意义在于解决关系带来的风险。
- AI 不能 bear risk，但未来可能可以 answer。
- 三角在形式上是完备的；角色分得越细，覆盖的 risk 越具体。可以从任意一对 conflict 入手；管理就是对人的管理。
- 好的系统应该拒绝恶意使用；用户恶意使用时，deployer 也应该 answer。

**2026-12-08**
- 承担风险的人不一定是 conflict 的双方。例如越狱对抗发生在用户和 model provider 之间，风险却落在第三方身上。

**2026-12-11**（来源：Claude Duet 对话，不是 claude.ai chat）
- 听了 Jason 的建议后（见 [[project-msd-team-move]]），用户认为 AI 风险三角这篇文章混淆了 AI Safety 和 AI Security：
  - Safety：让 AI 只在预期范围内做事，不越界。
  - Security：和攻击者有关，指滥用，或超出预期范围的使用。
- 正在找相关文献（听说有一篇普林斯顿的文章，具体是哪篇还没确认），并据此修改 LinkedIn 初稿。
