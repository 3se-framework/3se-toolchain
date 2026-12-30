# 3SE Toolchain

The 3SE toolchain puts the [3SE method](https://www.3se.info/3se-method/) to work: agent skills ask the questions, an MCP server records the answers in a model, and the [3SE ontology](https://www.3se.info/3se-onto/) gives people and AI agents the same definitions.

> From question to model.

## From a Question to a Checked Model

1. **Ontology** — gives every tool the same vocabulary and the same relations, and publishes the SHACL shapes a model is checked against.
2. **Agent skills** — Skills carry the 3SE method: they ask each role the questions of its analyses and lay the answers out as tables.
3. **MCP server** — writes the answers into one model, shared by every role: a single XML file.
4. **Verification and views** — the model is checked against its schema, its semantic rules and the ontology shapes, then views are rendered as diagrams.

## People and AI Agents on One Toolchain

| Link | Brings                        | Tool             | What it does |
|------|-------------------------------|------------------|--------------|
| 1    | Definitions                   | 3SE ontology     | Concepts, relationships, axioms and shapes shared by every agent |
| 2    | Understanding                 | 3SE agent skills | A chain of thoughts that defines each role's activity |
| 3    | Definitions and understanding | LLM              | Proposes, the human confirms or modifies |
| 4    | Definitions                   | 3SE MCP server   | Records the model and verifies it against the ontology shapes |
| 5    | Understanding                 | 3SE model        | One file every role reads and discusses |

The skills cover the business owner, product owner, project owner, service owner, system engineer, system architect, system configuration engineer, system quality engineer, system risk engineer and system validation engineer.

## One Server, One Model, Every Role

The 3SE MCP server speaks the Model Context Protocol, so an AI assistant can build, query and verify a 3SE model directly. It records decisions with their rationale, checks the model and renders its diagrams. It is evaluated on reference cases.

## 3SE in the Tools You Already Use

- **[arKItect](https://k-inside.com/en/products/)** — views and rules of an arKItect model implement the concepts of the 3SE ontology.
- **[Jama Connect](https://www.jamasoftware.com/platform/jama-connect/)** — item types and traceability relations mapped to the concepts of the 3SE ontology.

## The Page

The page served at [www.3se.info/3se-toolchain](https://www.3se.info/3se-toolchain/) is [`_site/index.html`](_site/index.html), deployed to GitHub Pages on every push to `main`.

---

© 2022 3SE — System, Safety & Security Engineering · [www.3se.info](https://www.3se.info/)

![CC_BY-NC-ND](https://www.3se.info/CC_BY-NC-ND.png)
