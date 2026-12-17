# João Melo

**Cybersecurity Architect · Azure & Entra ID · AppSec · DevSecOps · AI Security · GRC**

After more than 25 years in technology, I keep coming back to one question. **When software behaves as designed, what can still go wrong for the business?** I build small, reproducible experiments to make those risks visible before a change goes live.

## Three decisions to explore

| Engineering question | What changes in the experiment |
|---|---|
| [Can an agent act on a revoked approval?](https://github.com/efadder/ai-security-governance#decision-experiment) | Revoke a ticket at the exact moment of delivery. The broker blocks the action even though the message still matches. |
| [When does role eligibility create a conflict?](https://github.com/efadder/entra-id-security-toolkit#decision-experiment) | A payment preparer becomes eligible to approve. The decision moves from clear to review, then to hold on activation. |
| [Can an alert rule miss a burst of six events?](https://github.com/efadder/microsoft-sentinel-detection-library#decision-experiment) | At threshold five, a sliding window catches all three labeled positives. Fixed windows catch two. Both produce zero false alerts in this six-case sample. |

Each linked table comes from executable Python and synthetic data. The tests compare the published table with a fresh run. You can inspect the evidence directly on GitHub.

<details>
<summary>Em português · Por onde começar</summary>

Sou arquiteto de cibersegurança e investigo como decisões de software, identidade e infraestrutura podem afetar o negócio. Os exemplos acima mostram quando suspender uma ação, pedir revisão ou liberar uma mudança dentro do escopo avaliado.

Para explorar segurança de aplicações, veja [como uma exceção perde a validade](https://github.com/efadder/secure-code-review#decision-experiment). Para uma conversa com a liderança, compare [custo esperado e probabilidade de perda acima do limite](https://github.com/efadder/cloud-security-dashboard#decision-experiment). Todos os dados são fictícios.

</details>

## Public projects

| Project | What to test | Evidence |
|---|---|---|
| [AI Agent Security Gateway](https://github.com/efadder/ai-security-governance#decision-experiment) | Change a draft, revoke an approval or replay a ticket. | [Results](https://github.com/efadder/ai-security-governance/blob/main/examples/result.json) |
| [Cloud Security Posture Management](https://github.com/efadder/azure-security-assessment#decision-experiment) | Compare two Azure inventories and separate drift from missing evidence. | [Results](https://github.com/efadder/azure-security-assessment/blob/main/examples/result.json) |
| [Identity Security Intelligence](https://github.com/efadder/entra-id-security-toolkit#decision-experiment) | Separate active conflicts from roles that require activation. | [Results](https://github.com/efadder/entra-id-security-toolkit/blob/main/examples/result.json) |
| [Application Security Orchestrator](https://github.com/efadder/secure-code-review#decision-experiment) | Consolidate overlapping SARIF signals and review expired exceptions. | [Results](https://github.com/efadder/secure-code-review/blob/main/examples/result.json) |
| [Continuous Cyber Risk Intelligence](https://github.com/efadder/cyber-risk-assessment#decision-experiment) | Replay risk decisions and enforce independent closure. | [Results](https://github.com/efadder/cyber-risk-assessment/blob/main/examples/result.json) |
| [Compliance as Code](https://github.com/efadder/grc-framework-mapping#decision-experiment) | Evaluate scoped, dated evidence against a policy pack. | [Results](https://github.com/efadder/grc-framework-mapping/blob/main/examples/result.json) |
| [Software Supply Chain Security](https://github.com/efadder/devsecops-reference-architecture#decision-experiment) | Reconcile CycloneDX components and test Ed25519 verification. | [Results](https://github.com/efadder/devsecops-reference-architecture/blob/main/examples/result.json) |
| [Detection Engineering Platform](https://github.com/efadder/microsoft-sentinel-detection-library#decision-experiment) | Compare fixed and sliding windows for the same six cases. | [Results](https://github.com/efadder/microsoft-sentinel-detection-library/blob/main/examples/result.json) |
| [Secure Cloud Landing Zone](https://github.com/efadder/security-architecture-library#decision-experiment) | Compare identical storage settings under different Terraform actions. | [Results](https://github.com/efadder/security-architecture-library/blob/main/examples/result.json) |
| [Cybersecurity Executive Simulator](https://github.com/efadder/cloud-security-dashboard#decision-experiment) | Compare eight investment options under budget and uncertainty. | [Results](https://github.com/efadder/cloud-security-dashboard/blob/main/examples/result.json) |

### Reproduce a result

From any of the ten project roots, run the following with Python 3.11 or later. No cloud account or credentials are needed.

```sh
python run.py --check
python experiment.py
python -m unittest discover -v
```

The first command verifies the sample without writing a report. The second prints the comparison table. To filter the decisions locally, run `python run.py` and open `local/index.html`.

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
