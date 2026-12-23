# Healthcare competitors: agentic-framework comparison

## Scope and baseline

Snapshot: 23 Dec 2026. Vendor-page claims, not independent validation. Our public baseline is Dendryte's stated aim: help providers check insurance approvals before care and identify preventable claims issues, with evidence for staff (https://github.com/Dendryte-ltd). Implemented features are unverified; candidate gaps below are not confirmed missing features.

## Comparison at a glance

| Product | Offering | Opportunity to evaluate |
| --- | --- | --- |
| [GenHealth](https://genhealth.ai/product/ai-automation-for-health-plans) | Payer intake, eligibility, authorization and claims; policy-linked automation and licensed review. | Configurable routing and evidence-linked review. |
| [TachyHealth](https://tachyhealth.com/) | Claims review, coding, fraud and pharmacy; AiReview checks necessity, compliance and anomalies. | Specialist checks; automation boundaries unknown. |
| [HealthOrbit](https://healthorbit.ai/) | Provider scribe, receptionist, eligibility, coding and RCM; demo checks payer benefits from HIS data. | Workflow handoffs; review and orchestration unknown. |
| [Simplex Himes](https://www.simplexhimes.com/) | HIS/EMR and RCM with departmental systems, device interfaces and HL7 broker. | Departmental adapters; not evidence of an agent framework. |
| [Clinicea](https://clinicea.com/dentistry) (EMR context) | Flowsheets and smart intake support structured chart tasks and scenario-based sharing. | Chart-embedded tasks; autonomy not established. |

## Framework implications to evaluate
- Normalize EHR, payer and document inputs through adapters; preserve provenance for every finding.
- Separate policy checks from orchestration; version rules and attach evidence and citations to outcomes.
- Bound automation with configurable thresholds, human review and audit trails, especially for adverse or uncertain cases.
- Compose specialist workflows across eligibility, authorization and claims, with explicit handoffs and chart-embedded tasks.

These are design hypotheses, not confirmed product gaps. Validate against Dendryte's implementation and workflows before prioritizing; public pages do not establish competitors' agent architectures.