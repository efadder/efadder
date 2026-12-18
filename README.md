# João Melo

**Cybersecurity Architect · Azure & Entra ID · AppSec · DevSecOps · AI Security · GRC**

I work at the intersection of software, identity and business risk. In 25+ years in technology, the question I keep asking is **what can still go wrong when a system works exactly as designed?**

[Featured experiment](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/BEHAVIOR.md) · [Ten public labs](#public-projects) · [Em português](#em-português) · [GreatenX](#greatenx)

## Would I put this model in front of a security analyst?

**Three investigations a day.** I compared a nearest-neighbor model with two simple rules across 192 synthetic sign-in windows. Then I simulated a legitimate application rollout.

[![Before the rollout the model found 8 of 12 labeled cases. During the rollout it found 1. The median rule tied it in both periods.](https://raw.githubusercontent.com/efadder/microsoft-sentinel-detection-library/eb3def4ca84c7954b967ea3ee913ab7160507202/behavior.svg)](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/BEHAVIOR.md)

**My decision** · Keep the model in observation mode. On day 19, routine activity took every review slot. A user with sixteen failures never reached the analyst. Even before the rollout, a median rule matched the model's hit count.

[Inspect day 19](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/QUEUE.md) · [Read the Python](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/behavior.py) · [Challenge the tests](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/test_behavior.py)

### Two more decisions to test

| If you work in… | Try this | What the experiment shows |
|---|---|---|
| Identity governance | [Give a payment preparer approval rights](https://github.com/efadder/entra-id-security-toolkit#can-normal-behavior-override-conflicting-access) | Even routine behavior leaves the conflict on hold. Missing telemetry requires review. |
| AI governance | [Change only the evaluation dataset](https://github.com/efadder/ai-security-governance#what-exactly-did-the-reviewer-approve) | The summary reads exactly the same. The broker rejects the old approval. |

## Em português

Investigo como uma mudança técnica pode afetar pagamentos, acessos e decisões de negócio. No [experimento de detecção](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/GUIA.md), um novo aplicativo muda o comportamento legítimo dos usuários. Com três vagas diárias para investigação, o modelo passa de oito acertos para um em doze casos. A mediana empata nas duas etapas. O exemplo mostra como testar se a complexidade adicional compensa.

Para revisar permissões, veja [os nove cenários de identidade](https://github.com/efadder/entra-id-security-toolkit/blob/main/triage.py). Para avaliar investimentos, compare [custo esperado e probabilidade de perda acima do limite](https://github.com/efadder/cloud-security-dashboard#impact-and-retest). Os exemplos usam dados fictícios e rodam localmente.

## Public projects

Start with the impact table in each project or follow its **Guia PT-BR** for a hands-on walkthrough.

| Project | What to test | Run it |
|---|---|---|
| [AI Agent Security Gateway](https://github.com/efadder/ai-security-governance#impact-and-retest) | Change a draft, revoke an approval or replay a ticket. | [Guia PT-BR](https://github.com/efadder/ai-security-governance/blob/main/GUIA.md) · [Data](https://github.com/efadder/ai-security-governance/blob/main/examples/result.json) |
| [Cloud Security Posture Management](https://github.com/efadder/azure-security-assessment#impact-and-retest) | Compare two Azure inventories and separate drift from missing evidence. | [Guia PT-BR](https://github.com/efadder/azure-security-assessment/blob/main/GUIA.md) · [Data](https://github.com/efadder/azure-security-assessment/blob/main/examples/result.json) |
| [Identity Security Intelligence](https://github.com/efadder/entra-id-security-toolkit#impact-and-retest) | Separate active conflicts from roles that require activation. | [Guia PT-BR](https://github.com/efadder/entra-id-security-toolkit/blob/main/GUIA.md) · [Data](https://github.com/efadder/entra-id-security-toolkit/blob/main/examples/result.json) |
| [Application Security Orchestrator](https://github.com/efadder/secure-code-review#impact-and-retest) | Consolidate overlapping SARIF signals and review expired exceptions. | [Guia PT-BR](https://github.com/efadder/secure-code-review/blob/main/GUIA.md) · [Data](https://github.com/efadder/secure-code-review/blob/main/examples/result.json) |
| [Continuous Cyber Risk Intelligence](https://github.com/efadder/cyber-risk-assessment#impact-and-retest) | Replay risk decisions and enforce independent closure. | [Guia PT-BR](https://github.com/efadder/cyber-risk-assessment/blob/main/GUIA.md) · [Data](https://github.com/efadder/cyber-risk-assessment/blob/main/examples/result.json) |
| [Compliance as Code](https://github.com/efadder/grc-framework-mapping#impact-and-retest) | Evaluate scoped, dated evidence against a policy pack. | [Guia PT-BR](https://github.com/efadder/grc-framework-mapping/blob/main/GUIA.md) · [Data](https://github.com/efadder/grc-framework-mapping/blob/main/examples/result.json) |
| [Software Supply Chain Security](https://github.com/efadder/devsecops-reference-architecture#impact-and-retest) | Reconcile CycloneDX components and test Ed25519 verification. | [Guia PT-BR](https://github.com/efadder/devsecops-reference-architecture/blob/main/GUIA.md) · [Data](https://github.com/efadder/devsecops-reference-architecture/blob/main/examples/result.json) |
| [Detection Engineering Platform](https://github.com/efadder/microsoft-sentinel-detection-library#impact-and-retest) | Compare fixed and sliding windows for the same six cases. | [Guia PT-BR](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/GUIA.md) · [Data](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/examples/result.json) |
| [Secure Cloud Landing Zone](https://github.com/efadder/security-architecture-library#impact-and-retest) | Compare identical storage settings under different Terraform actions. | [Guia PT-BR](https://github.com/efadder/security-architecture-library/blob/main/GUIA.md) · [Data](https://github.com/efadder/security-architecture-library/blob/main/examples/result.json) |
| [Cybersecurity Executive Simulator](https://github.com/efadder/cloud-security-dashboard#impact-and-retest) | Compare eight investment options under budget and uncertainty. | [Guia PT-BR](https://github.com/efadder/cloud-security-dashboard/blob/main/GUIA.md) · [Data](https://github.com/efadder/cloud-security-dashboard/blob/main/examples/result.json) |

### Reproduce a result

From any of the ten project roots, run the following with Python 3.11 or later. No cloud account or credentials are needed.

```sh
python run.py --check
python retest.py
python -m unittest discover -v
```

Open `local/retest/index.html` for a before-and-after review. Each report lists the measures, changed evidence, next actions and the people or teams responsible. The accompanying JSON includes both input hashes. Run `python experiment.py` for an additional sensitivity test.

[Downloadable portfolio](https://github.com/efadder/security-architecture-library/blob/main/portfolio.html) · Save the HTML file and open it locally to explore all ten cases and the investment simulator.

## GreatenX

I’m building two private research projects. Both use synthetic examples to make decisions easier to inspect and challenge.

| Project | Question | What I test |
|---|---|---|
| **GRI** · GreatenX Risk Intelligence | Did a change introduce a second payment or just a second attempt? | Replay a settlement, count committed effects and withhold judgment when the ledger is unavailable. |
| **GABI** · Market intelligence | Is an inbound request worth reviewing? | Check permission, evidence, competing explanations and delivery capacity before a human decision. |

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
