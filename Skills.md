> Documents ProbeMatrix Learnings Coach v2.0.0a4. Source: [docs/manual/Skills.md](https://github.com/ashley-eyekyam/probematrix-learnings-coach/blob/main/docs/manual/Skills.md). Edit there, not here: this page is replaced on every release.

# Skills

The Learnings Coach is 23 agent skills that share one engine. You rarely need to name a skill: describe what you want and who it is for, and the hub skill picks the right one. This page lists every skill, grouped by the audience it serves. Each name links to the skill's own page.

**Start here:** [learnings-coach](Skill-learnings-coach) sets up the workspace for an export and routes your request. Every other skill relies on it.

## Set-up and analysis

These skills prepare the ground or analyse the whole investigation. Their outputs feed the audience packs.

| Skill | What it gives you | Typical request |
|---|---|---|
| [learnings-coach](Skill-learnings-coach) | workspace, profile, routing | "What should we learn from this export?" |
| [learning-clusters](Skill-learning-clusters) | findings by function, level and relation; unplaced roles resolved | "Who in the organisation should learn?" |
| [organisation-learning-map](Skill-organisation-learning-map) | offline dashboard and rollout plan | "Who needs to learn what?" |
| [learnings-register](Skill-learnings-register) | the Learnings Register in JSON, Markdown and Excel | "A lessons-learned register in Excel" |
| [cluster-learning-dossier](Skill-cluster-learning-dossier) | every learning for one function | "What does maintenance need to learn?" |
| [causal-map](Skill-causal-map) | causal graph and pathway stories | "How do the factors connect?" |
| [precursor-timeline](Skill-precursor-timeline) | dated warnings and how they were handled | "Did we see this coming?" |
| [interface-learnings](Skill-interface-learnings) | what fell between departments | "What fell through the cracks?" |
| [barrier-learnings](Skill-barrier-learnings) | failed barriers and how strong the fixes should be | "Why didn't our safeguards work?" |
| [report-comparison](Skill-report-comparison) | a fair comparison with an official report | "Compare this with the enquiry report" |

## By level of the organisation

One skill for each tier, from the sharp end to the board.

| Audience | Tier | Skill | What it gives you |
|---|---|---|---|
| Operators, technicians, fitters, crews, security staff | T1 | [frontline-learning-cards](Skill-frontline-learning-cards) | Learning Cards, toolbox talks, a "stop and ask" list |
| Shift in-charges, supervisors, permit issuers, signatories | T2 | [supervisor-coach](Skill-supervisor-coach) | checklists, hold points, what to refuse |
| Department and function managers | T3 | [manager-coach](Skill-manager-coach) | system learnings, indicators, a 90-day agenda |
| Plant manager, site leadership team | T4 | [site-leadership-coach](Skill-site-leadership-coach) | decisions, trade-offs, culture signals, a workshop |
| CEO, executive committee, corporate functions | T5 | [top-management-brief](Skill-top-management-brief) | transferability, policy, enterprise decisions |
| The board and its safety or risk committee | T5 | [board-brief](Skill-board-brief) | governance learnings, questions to ask, assurance |

## By specialist audience

| Audience | Skill | What it gives you |
|---|---|---|
| Auditors, inspectors, certification bodies, insurers | [auditor-assurance-pack](Skill-auditor-assurance-pack) | audit test points, sampling, evidence requests |
| Investigators and HSE professionals | [investigator-coach](Skill-investigator-coach) | evidence gaps, key questions, interviews, method lessons |
| Training managers and instructors | [training-designer](Skill-training-designer) | training-needs map, modules, assessments |
| Fire services, emergency teams, incident command | [emergency-response-learnings](Skill-emergency-response-learnings) | response timeline, plan gaps, drills |
| Engineering, integrity, change control, instrumentation | [engineering-integrity-learnings](Skill-engineering-integrity-learnings) | technical learnings and pending decisions |
| Procurement, stores, vendors, contractors | [supply-chain-contractor-learnings](Skill-supply-chain-contractor-learnings) | sourcing and contractor learnings |
| Safety committees and workforce representatives | [safety-committee-guide](Skill-safety-committee-guide) | a discussion guide and questions to raise |

## What every skill does the same way

- It reads the findings through the engine's [select](Command-select) command, with filters for tier, level, function and rating. Sixteen skills also have a recorded **preset** (`pmlc select <ws> --preset <skill>`) that runs the same gather calls in one go.
- It writes a **pack**: a JSON file the engine checks with [check-pack](Command-check-pack) and renders with [pack](Command-pack) to an offline HTML page and a Markdown file. The register skill writes a register instead.
- It follows the [learning principles](https://github.com/ashley-eyekyam/probematrix-learnings-coach/blob/main/skills/learnings-coach/references/learning-principles.md): roles only, no blame, every sentence traced to Finding and Evidence IDs, learnings counted rather than finding instances.
- Its outputs are marked "Learning purposes: not a statutory document" and stay **draft** until a person signs them off (see [Review and sharing](Review-and-sharing)).

For ready-made sequences of skills, see [Workflows and recipes](Workflows-and-recipes). Each page uses the words in the [Glossary](Glossary).
