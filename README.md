# Agent-Native Product Skills

Simple skills for designing and reviewing products where agents are first-class citizens.

## What’s in this repo?

### 1. `agent-native-product`
Use this when you are **starting a new product** or designing a new AI feature.

It helps you turn an idea into:
- a capability map
- atomic tools
- CRUD coverage
- a shared workspace plan
- a system prompt skeleton
- a simple implementation sequence

### 2. `agent-native-product-audit`
Use this when you want to **review a product, spec, or codebase** and check whether it is actually agent-native.

It scores the product on:
- parity
- tool granularity
- CRUD completeness
- shared workspace
- context injection
- explicit completion
- UI visibility
- emergent capability

## The core idea

A product is agent-native when:

1. **Whatever the user can do, the agent can do too**
2. **Tools are small building blocks, not giant workflows**
3. **New features can often be added with prompts, not code**
4. **The agent can solve useful requests you did not explicitly design for**

## Repo structure

```text
skills/
├── agent-native-product/
│   └── SKILL.md
└── agent-native-product-audit/
    └── SKILL.md
```

## How to install

### Pi

Copy these folders into:

```bash
~/.pi/agent/skills/
```

Example:

```bash
cp -R skills/agent-native-product ~/.pi/agent/skills/
cp -R skills/agent-native-product-audit ~/.pi/agent/skills/
```

### Claude Code

Copy these folders into:

```bash
.claude/skills/
```

Example:

```bash
mkdir -p .claude/skills
cp -R skills/agent-native-product .claude/skills/
cp -R skills/agent-native-product-audit .claude/skills/
```

## How to use

### Design a new product

```text
/agent-native-product AI-native CRM for recruiters
```

Or:

```text
/agent-native-product personal research app for founders
```

### Audit an existing product

```text
/agent-native-product-audit meeting notes assistant
```

Or point it at a spec or codebase area and ask it to review the architecture.

## Example outputs

### `agent-native-product`
Creates a blueprint with:
- product outcome
- core entities
- capability map
- tool design
- CRUD coverage
- shared workspace and data model
- agent loop
- prompt skeleton
- UI integration
- risks and anti-patterns

### `agent-native-product-audit`
Creates a report with:
- overall verdict
- scorecard
- major gaps
- priority fixes
- capability map snapshot
- tool review
- one open-ended test

## Who this is for?

- founders building AI products
- product engineers designing agent workflows
- teams turning “AI features” into real product architecture
- anyone who wants agents to do more than just route to backend functions

## Keep in mind

These skills push toward a simple rule:

> Build tools as primitives. Let the agent achieve outcomes in a loop.

That usually means:
- fewer workflow-shaped tools
- more shared data between user and agent
- more explicit completion signals
- better context in system prompts

## License

MIT
