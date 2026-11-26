# Skills and plugins

Good sources of inspiration, and some worth reusing directly. This changes fast;
everything here is current only as of the date it was checked.

For JPro's own skills and plugins, see [internal repos](further-reading.md#internal).

**General rule: never install several full workflow packs on top of each other.**
You end up with a bloated context and confused agents. Pick one, or borrow parts.

## Skill collections

Everyone should have looked at these. None is perfect for everyone, but all are good
inspiration and starting points for your own skills and plugins.

| Collection | What it is | Best when | Checked |
| --- | --- | --- | --- |
| [pstack / poteto](https://github.com/cursor/plugins/blob/main/pstack/README.md) (Lauren Tan) | One router (`/poteto-mode`) that picks a playbook, digs into existing code and cross-checks with several models. | Quality in an unfamiliar codebase is the bottleneck. | 2026-11-05 |
| [Skills for Real Engineers](https://github.com/mattpocock/skills) (Matt Pocock) | Small, composable skills you call yourself, like `grill-me`, `to-spec` and `to-tickets`. Focus on nailing the requirements up front. | Requirements are unclear and you want to drive the process. | 2026-11-05 |
| [agent-skills](https://github.com/addyosmani/agent-skills) (Addy Osmani) | One fixed procedure, Define → Plan → Build → Verify → Review → Ship (`/spec`, `/plan`, `/build`, `/test`, `/review`, `/ship`), with quality gates and a human approving along the way. Built on [Software Engineering at Google](https://abseil.io/resources/swe-book) and [Google's engineering practices](https://google.github.io/eng-practices/). See the [blog post](https://addyosmani.com/blog/agent-skills/) and [getting started](https://skills.addy.ie/docs/getting-started/). | A team wants the same standard from idea to production. | 2026-11-05 |
| [Superpowers](https://github.com/obra/superpowers) (obra) | The "original" pack: brainstorm, plan, test first, systematic debugging. Very easy to start with, and very effective. | You want a full method with little setup. | 2026-11-05 |
| [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin) (Every) | Brainstorm → plan → work → review, and saves learnings so the next round goes smoother. | You want each round to make the next one better. | 2026-11-05 |
| [gstack](https://github.com/garrytan/gstack) (Garry Tan) | Turns the agent into a virtual team: CEO, eng manager, designer, reviewer, QA with a real browser, security (OWASP + STRIDE) and release engineer. See [why gstack](https://github.com/garrytan/gstack/blob/main/docs/why-gstack.md). | You want role-based review across product, design and engineering. | 2026-11-05 |

## Single skills worth a look

- [Review Squad](https://github.com/2389-research/review-squad): long the gold standard for thorough reviews (security, domain logic, functional requirements, UX, language). Others have caught up.
- **Work in progress.** [Worldview Synthesis](https://github.com/2389-research/worldview-synthesis) uses a structured interview to surface beliefs and
  the tensions between them. A similar interview might help a large organisation collect its business rules in one place.
  Whether this is the right tool for that is not settled, and it needs to be discussed and coordinated first.

## Inspiration and sources

- [2389 Research](https://2389.ai/research/): lots of interesting work.
- [AgentFlows: best agent skill collections](https://agentflows.sh/collections).
- [Comparison of skill collections](https://github.com/addyosmani/agent-skills/blob/main/docs/comparison.md) (Addy Osmani).
- [Software Engineering at Google](https://abseil.io/resources/swe-book).
