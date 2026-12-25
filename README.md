# Remote Service Audit First

Audit first for remote service diagnosis: prove the field exists in this version, state the route before judging a value, change one variable, and prove logging before reading absence as proof.

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

A port looks wrong in the panel. Name the full route (direct or proxied, transport, entry port) first, then judge the port against that route only.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/remote-service-audit-first.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Remote Service Audit First（中文说明）

远程服务诊断先审计：先证明字段在当前版本存在，先说清路由再判断取值，一次改一个变量，先证明日志能记录该事件再把无日志当证据。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

面板里端口看起来不对时，先说清完整路由（直连或代理、传输方式、入口端口），再只按该路由判断端口。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/remote-service-audit-first.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=remote-service-audit-first).
