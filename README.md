![Aleksei Kovalev - QA Automation Engineer](assets/banner.png)

QA Automation Engineer. I build test automation from scratch, and I make sure neither a suite nor an AI agent ever reports "it works" without proof.

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-555555?style=flat)
![CI/CD](https://img.shields.io/badge/CI%2FCD-555555?style=flat)
![Allure](https://img.shields.io/badge/Allure-555555?style=flat)
![Zephyr Scale](https://img.shields.io/badge/Zephyr_Scale-555555?style=flat)
![Splunk](https://img.shields.io/badge/Splunk-555555?style=flat)

**Now:** QA engineer on a newly formed QA team at a major Russian tech company (details under NDA).

**Previous role:** sole QA engineer on a 13-person product team shipping the customer-facing services of a major Russian insurer. I built the Playwright + TypeScript automation from scratch: 300 tests, a 200+ case regression that ran in 15 minutes before every release, and a smoke suite that ran in CI after every deploy in under 5 minutes instead of ~40-50 minutes by hand. Each release went out with my go/no-go recommendation.

### What I build

**[paranoid-qa](https://github.com/akovalion/paranoid-qa)** - Claude Code skills that turn an AI agent into a meticulous QA engineer. Evidence or it didn't happen.

- A chain of skills: requirements → test cases → execution → defects → automated-test review
- Checklists covering UI states, payloads, responsive layouts and cross-browser behaviour
- A catalogue of review rules for Playwright tests, derived from the official docs and real project practice
- Commit gates: a hook blocks the commit until a fresh green run exists

MIT licensed. Built for my own daily work, then opened up.

**[claude-code-test-gates](https://github.com/akovalion/claude-code-test-gates)** - three Claude Code hooks that stop an AI agent from committing or ending its turn while tests are red or stale. The demo stand behind my hooks article.

### What I write

Articles about AI in testing on [Habr](https://habr.com/ru/users/Kova13v/), in Russian:

- [I banned Claude from saying "it works" without proof](https://habr.com/ru/articles/1058134/) - the story behind paranoid-qa
- [Who found more bugs, the agent or me?](https://habr.com/ru/articles/1085288/) - 11 weeks logged: 277 agent hours against 213 of mine, 94 confirmed findings, what an agent-hour costs
- [Claude Code hooks: no commit until the tests have run](https://habr.com/ru/articles/1062206/) - commit gates in practice
- [page.waitForTimeout is just a warning](https://habr.com/ru/articles/1058692/) - why a green lint doesn't save Playwright tests

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/aleksei-kovalev-qa/) · [Habr](https://habr.com/ru/users/Kova13v/) · [Telegram](https://t.me/akovalion)
