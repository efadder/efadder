# João Melo

**Cybersecurity Architect · Azure & Entra ID · AppSec · DevSecOps · AI Security · GRC**

After more than 25 years in technology, I keep coming back to one question. **When software behaves as designed, what can still go wrong for the business?** I build small, reproducible experiments to make those risks visible before a change goes live.

## Three decisions to explore

| Engineering question | What changes in the experiment |
|---|---|
| [Can an agent act on a revoked approval?](https://github.com/efadder/ai-security-governance#impact-and-retest) | Revoke a ticket at delivery time or change the document version. The broker blocks the action even though the message still matches. |
| [When does role eligibility create a conflict?](https://github.com/efadder/entra-id-security-toolkit#impact-and-retest) | A payment preparer becomes eligible to approve. The decision moves from clear to review, then to hold on activation. |
| [Can an alert rule miss a burst of six events?](https://github.com/efadder/microsoft-sentinel-detection-library#impact-and-retest) | At threshold five, a sliding window catches all three labeled positives. Fixed windows catch two. Both produce zero false alerts in this six-case sample. |

Each experiment runs locally with synthetic data. The tests compare the published tables with a fresh run. You can inspect the evidence directly on GitHub.

<details>
<summary>Em português · Por onde começar</summary>

Sou arquiteto de cibersegurança e investigo como decisões de software, identidade e infraestrutura podem afetar o negócio. Os exemplos acima mostram quando suspender uma ação, pedir revisão ou liberar uma mudança dentro do escopo avaliado.

Para explorar segurança de aplicações, veja [como uma exceção perde a validade](https://github.com/efadder/secure-code-review#impact-and-retest). Para uma conversa com a liderança, compare [custo esperado e probabilidade de perda acima do limite](https://github.com/efadder/cloud-security-dashboard#impact-and-retest). Todos os dados são fictícios. Cada guia em português traz um teste prático, o resultado esperado e uma forma de contestar a conclusão.

</details>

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

## GreatenX · Work in progress

I’m building two private research projects. Both use synthetic examples to make decisions easier to inspect and challenge.

| Project | Question | What I test |
|---|---|---|
| **GRI** · GreatenX Risk Intelligence | Did a change introduce a second payment or just a second attempt? | Replay a settlement, count committed effects and withhold judgment when the ledger is unavailable. |
| **GABI** · Market intelligence | Does a new market signal justify action? | Compare evidence, competing explanations, timing and conflicts of interest before recommending further research. |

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
