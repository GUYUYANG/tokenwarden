# Manual verification escape hatch / 手动验证出口

This is reusable guidance for coding agents and their human operators. It is not a
deterministic runtime guard.
这是给编程代理及其使用者复用的行为约定，不是确定性运行时守卫。

## Problem / 问题

An agent can verify a deterministic build, test, or API call cheaply. A short GUI
interaction is different: the human may only need to click once and look at the result,
while the agent may need coordinate-based mouse events, synthetic shortcuts,
accessibility-tree inspection, multiple screenshots, and repeated guesses about visual
state.
代理验证确定性的构建、测试或 API 调用通常很便宜；短 GUI 交互则不同。用户可能只需点
一次并看一眼结果，代理却要使用坐标鼠标事件、合成快捷键、检查可访问树、拍摄多张
截图，并反复猜测界面状态。

In one retained session, a 58-minute interface task ended with a final interaction turn
of 31 minutes, 178 model calls, four compactions, and repeated screenshot-based attempts
to prove a selection-and-search flow that a human could check in seconds. The expensive
part was not the feature logic; it was proving the GUI interaction through automation.
在一次保留的会话中，58 分钟的界面任务最后包含 31 分钟的交互回合、178 次模型调用和
4 次压缩，并反复用截图证明一个用户几秒即可确认的选区搜索流程。昂贵部分不是功能逻辑，
而是用自动化证明 GUI 交互。

The exact per-action charge cannot be inferred from those aggregate counts alone.
仅凭这些聚合计数，不能推断每一次具体操作的准确费用。

## Decision rule / 决策规则

Ask the user once, before starting a long GUI-proof loop, when all of these are true:
当以下条件同时成立时，在开始长时间 GUI 取证前询问用户一次：

1. the user can observe the required result in a few seconds;
   用户可以在几秒内观察到所需结果；
2. no deterministic test, API, or one-step check can prove it directly;
   没有确定性测试、API 或单步检查可以直接证明它；
3. agent verification would require coordinate clicks, drag selection, synthetic
   hotkeys, multiple screenshots, or repeated visual-state guesses.
   代理验证需要坐标点击、拖拽选择、合成热键、多张截图或反复判断界面状态。

Suggested question / 建议询问：

> 这一步你手工确认大约只要几秒；我自动验证可能需要几分钟。你要现在手动验证，
> 还是让我继续自动验证？

Do not interrupt for deterministic tests, a single automated check, or a native tool
that can verify the behavior directly.
对于确定性测试、单步自动检查，或可直接验证行为的原生工具，不要打断用户。

## Bounded fallback / 有界回退

- If automatic verification was chosen, allow at most two materially different GUI
  attempts without new state evidence.
  如果用户选择自动验证，在没有新状态证据时最多允许两次实质不同的 GUI 尝试。
- Stop after about three minutes without new evidence and report the blocker.
  约三分钟没有新证据时停止，并报告阻塞点。
- Do not repeat equivalent coordinate clicks, shortcuts, or screenshots under a
  different command name.
  不要用不同命令名重复等价的坐标点击、快捷键或截图。

## Manual handoff / 人工验证交接

When the user chooses manual verification:
当用户选择手动验证时：

1. give a short numbered checklist;
   给出简短的编号检查清单；
2. state the expected observation;
   说明预期现象；
3. request a compact result such as `通过，看到了什么` or `失败，现象是什么`;
   请求简短结果，例如“通过，看到了什么”或“失败，现象是什么”；
4. keep the acceptance row `待手动验证` until the reply arrives;
   在收到回复前保持验收项为“待手动验证”；
5. do not claim `runtime verified` from automation that only moved the pointer or
   captured a screenshot.
   不要根据“只移动了指针或拍了截图”的自动化宣称“已运行验证”。

## Copyable agent policy / 可复制的代理约定

```md
## Manual verification escape hatch

When a final GUI proof would require coordinate clicks, drag selection, synthetic
hotkeys, multiple screenshots, or repeated visual-state guesses, but the user can
confirm the result in seconds, ask once:

"这一步你手工确认大约只要几秒；我自动验证可能需要几分钟。你要现在手动验证，还是让我继续自动验证？"

Do not ask when a deterministic test or native tool can verify the result directly.
After two materially different GUI attempts without new evidence, or about three
minutes without progress, stop and ask. If the user chooses manual verification, give
a short checklist and wait for `通过/失败 + 现象`; keep the item `待手动验证` until then.
```

## Scope / 边界

This policy reduces avoidable retries when the agent follows project or user
instructions. It does not intercept tools, cancel a running turn, or guarantee that a
particular host exposes a native confirmation dialog.
该约定可以在代理遵循项目或用户指令时减少可避免的重试。它不会拦截工具调用、取消正在
运行的回合，也不保证某个宿主提供原生确认弹窗。
