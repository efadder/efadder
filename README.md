# João Melo

**Cybersecurity Architect · Cloud Security · AppSec · DevSecOps · GRC · AI Security**

I work at the intersection of software, identity and business risk. Over 25 years in technology, one question has stayed with me. **When the code behaves as designed, what can still go wrong for the business?**

## GreatenX · Work in progress

I’m building two private research projects. Both use synthetic examples to make decisions easier to inspect and challenge.

| Project | Question | What I test |
|---|---|---|
| **GRI** · GreatenX Risk Intelligence | Did a change introduce a second payment or just a second attempt? | Replay a settlement, count committed effects and withhold judgment when the ledger is unavailable. |
| **GABI** · Market intelligence | Does a new market signal justify action? | Compare evidence, competing explanations, timing and conflicts of interest before recommending further research. |

My public work includes [an agent approval experiment](https://github.com/efadder/ai-security-governance), [a risk decision replay](https://github.com/efadder/cyber-risk-assessment) and [an executive decision simulator](https://github.com/efadder/cloud-security-dashboard). The full collection is below.

## How I make engineering decisions

- **Premeditatio malorum** · Describe a plausible failure before a change. Define what would disprove it.
- **Vincit qui se vincit** · Challenge my own conclusions and invite independent review.
- **Construa-se** · Build one capability at a time. Measure the result and revisit the decision.
- **Occam’s razor** · Start with the simplest adequate approach. Add complexity when the evidence justifies its cost.

*Anticipation, preparation, vigilance, truth, prudence, adaptation, excellence and deliberate growth guide this work.*

<details>
<summary>Em português · O que estou construindo</summary>

Na GreatenX, investigo o que uma mudança técnica pode provocar no negócio. O **GRI** compara o comportamento esperado com os efeitos observados. O **GABI** ajuda a distinguir um sinal de mercado de uma necessidade comprovada. Ambos estão em desenvolvimento privado.

Uma convicção orienta meus experimentos. Antes de recomendar uma ação, preciso explicar qual evidência a sustenta, o que ainda desconheço e o que me faria mudar de ideia.

**Simplicidade por concepção. Complexidade por necessidade. Decisões por evidências.**

</details>

### Areas of Expertise

- Cloud Security & Architecture
- Identity & Access Management
- Application Security
- DevSecOps & Secure SDLC
- Cyber Risk Management
- Security Automation
- Artificial Intelligence Security
- Governance, Risk & Compliance

## Public projects

Explore ten offline security engineering demos. Each includes synthetic data, decision logic, regression tests and a reproducible report.

**Start here** · [Browse the interactive portfolio](https://github.com/efadder/security-architecture-library/blob/main/portfolio.html) by downloading the HTML file and opening it locally. No installation or sign-in is required to explore the examples.

| Project | What to try | Evidence |
|---|---|---|
| [AI Agent Security Gateway](https://github.com/efadder/ai-security-governance) | Reject altered messages and reused approvals in a simulated agent workflow. | [Results](https://github.com/efadder/ai-security-governance/blob/main/examples/result.json) |
| [Cloud Security Posture Management](https://github.com/efadder/azure-security-assessment) | Compare two Azure inventories and separate drift from missing evidence. | [Results](https://github.com/efadder/azure-security-assessment/blob/main/examples/result.json) |
| [Identity Security Intelligence](https://github.com/efadder/entra-id-security-toolkit) | Trace inherited access, conflicting roles and policy exceptions. | [Results](https://github.com/efadder/entra-id-security-toolkit/blob/main/examples/result.json) |
| [Application Security Orchestrator](https://github.com/efadder/secure-code-review) | Consolidate overlapping SARIF signals and review expired exceptions. | [Results](https://github.com/efadder/secure-code-review/blob/main/examples/result.json) |
| [Continuous Cyber Risk Intelligence](https://github.com/efadder/cyber-risk-assessment) | Replay risk decisions and enforce independent closure. | [Results](https://github.com/efadder/cyber-risk-assessment/blob/main/examples/result.json) |
| [Compliance as Code](https://github.com/efadder/grc-framework-mapping) | Evaluate scoped, dated evidence against a policy pack. | [Results](https://github.com/efadder/grc-framework-mapping/blob/main/examples/result.json) |
| [Software Supply Chain Security](https://github.com/efadder/devsecops-reference-architecture) | Reconcile CycloneDX components and test Ed25519 verification. | [Results](https://github.com/efadder/devsecops-reference-architecture/blob/main/examples/result.json) |
| [Detection Engineering Platform](https://github.com/efadder/microsoft-sentinel-detection-library) | Measure alert precision and recall across time windows. | [Results](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/examples/result.json) |
| [Secure Cloud Landing Zone](https://github.com/efadder/security-architecture-library) | Inspect Azure storage changes in a Terraform plan before rollout. | [Results](https://github.com/efadder/security-architecture-library/blob/main/examples/result.json) |
| [Cybersecurity Executive Simulator](https://github.com/efadder/cloud-security-dashboard) | Compare eight investment options under budget and uncertainty. | [Results](https://github.com/efadder/cloud-security-dashboard/blob/main/examples/result.json) |

### Reproduce a decision

From a project root, run `python run.py` with Python 3.11 or later. Open `local/index.html` to inspect results. Run `python -m unittest discover -v` for regression tests. Review each project's assumptions before adapting it. The examples require no access to enterprise systems.
