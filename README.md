![just-ask, reviewed by Shishka](assets/banner.png)

# just-ask

**The agent skill that makes any codebase do whatever you need, without breaking it.**

![tests](https://img.shields.io/badge/tests-there%20are%20none-brightgreen)
![license](https://img.shields.io/badge/license-MIT-blue)
![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-blueviolet)
![lines](https://img.shields.io/badge/lines%20of%20instructions-4-orange)
![dependencies](https://img.shields.io/badge/dependencies-a%20frontier%20model-lightgrey)

Point Claude Code (or any agent that supports Agent Skills) at an existing app or a new project and say *"do the thing I need."*

It works the way a careful engineer would:

1. **Understand:** reads what you asked. All of it.
2. **Clarify:** if your request is vague, it asks you. Like a colleague.
3. **Do:** does the thing.
4. **Verify:** checks that the thing is done.
5. **Report:** tells you what it did.

## Supported use cases

- Post-quantum cryptography migration
- Accessibility audits
- GDPR compliance reviews
- Migrating from Java 8 to Java 21
- Writing unit tests
- Refactoring that one 4,000-line class
- Anything else you can describe in a sentence

## Install in Claude Code

```
/plugin marketplace add Dlitosh/just-ask
/plugin install just-ask@just-ask
```

## How it works

The full source of the skill:

```markdown
Do what the user asked.
Do it carefully, the way a careful engineer would.
If you're not sure what they meant, ask them.
When you're done, tell them what you did.
```

That's it. That's the whole skill. The README is longer than the product.

## Advanced usage

For best results, skip the install step and type what you need into Claude Code directly. Early benchmarks show identical performance.

## Quality assurance

Every release is reviewed by Shishka, Chief Scepticism Officer (Pomeranian, 1 head of fluff). His verdict so far: *"...that's it?"*

## Disclaimer

It's an assistant, not a certification or an audit. Provided as is, with no warranty. Review every change and test it yourself before using it in production. (This part is not a joke.)

## License

MIT. 100% open source. All four lines of it.
