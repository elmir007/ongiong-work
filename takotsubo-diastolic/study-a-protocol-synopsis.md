# STUN-LOAD

## The diastolic cost of stunned versus necrotic myocardium in acute anterior ST-elevation myocardial infarction

**Protocol synopsis, version 0.1 (draft for investigator review)**

---

## 1. Rationale in one paragraph

Clinical reasoning assumes that extensive akinesia raises left ventricular filling pressure. Takotsubo syndrome is the counter-example usually invoked, but the invasive data refute the strong form of that claim: mean LVEDP in the acute phase is 19–25 mmHg across three consecutive series, the apical variant is the stiffest, and LVEDP above 22.5 mmHg predicts in-hospital deterioration. What survives is a *relative* dissociation, supported by (a) isoprenaline-takotsubo rats having lower LVEDP than LAD-ligation rats at two hours, and (b) the "takotsubo effect" in anterior STEMI, where patients whose contractile defect exceeds their perfusion defect have markedly worse ejection fraction and strain but no difference in filling pressure.

This generates a single testable proposition: **loss of shortening contributes little to diastolic pressure; the material and extrinsic consequences of necrosis — rigor, oedema, interstitial haemorrhage, border-zone tethering, acute dilation against the pericardium — contribute most of it.** STUN-LOAD estimates the marginal diastolic cost of a gram of akinetic-but-viable myocardium against a gram of necrotic myocardium, within the same disease and the same patient. The resulting coefficient contrast is the keystone for any attempt to pharmacologically emulate takotsubo central haemodynamics in large infarction.

## 2. Objective

**Primary.** Estimate the difference in marginal effect on 24-hour pulmonary capillary wedge pressure between necrotic and stunned myocardial mass in first anterior STEMI treated by primary PCI.

**Secondary.** Determine whether intramyocardial haemorrhage, microvascular obstruction and extracellular volume — rather than akinetic mass — account for diastolic stiffness; and whether left atrial reservoir strain tracks invasive filling pressure in infarction as tightly as it does in takotsubo.

## 3. Design

Prospective, single-centre, observational mechanistic cohort with protocol-mandated invasive haemodynamics and paired cardiovascular magnetic resonance. No randomised intervention. Sahlgrenska University Hospital; screening and baseline covariates drawn from SWEDEHEART/SCAAR.

## 4. Population

**Inclusion.** First anterior STEMI; primary PCI of the LAD with final TIMI 3 flow; age 18–85; written informed consent (deferred consent for index-procedure measurements per Swedish practice, with confirmatory consent within 24 h).

**Exclusion.** Prior myocardial infarction or CABG; moderate or greater valvular disease; atrial fibrillation at enrolment (prespecified exploratory cohort instead, since the atrial booster contribution to LVEDP differs); mechanical circulatory support in situ at the time of the 24-hour measurement; eGFR < 30 mL/min/1.73 m²; contraindication to CMR.

**Target enrolment.** n = 150 with complete paired data (see Section 8). Anticipated screening-to-enrolment ratio and annual anterior STEMI volume at Sahlgrenska to be inserted from local SCAAR data — *placeholder, not estimated here*.

## 5. The central design decision: temporal alignment

Exposure and outcome are measured **in the same 24–36 hour window**, not at separate times.

| Time | Procedure |
|---|---|
| T0 (end of primary PCI, TIMI 3) | LVEDP and LV pre-A diastolic pressure via fluid-filled pigtail; PA catheter inserted |
| T0 + 6, 12, 24 h | Mean PCWP, RA pressure, cardiac output (thermodilution), heart rate, MAP |
| 24–36 h | **CMR #1 immediately preceded by the paired PCWP recording**; transthoracic echo with LA strain |
| Day 3–5 | NT-proBNP, hs-troponin T peak; no imaging |
| 3 months | CMR #2 (final scar mass, LVEDV, remodelling) |

Measuring the mass partition days after the haemodynamics would import a measurement-error bias **in the direction of the hypothesis** (stunned mass recovers between 24 h and day 5, so a late scan underestimates stunned mass at 24 h and attenuates its coefficient toward zero). Aligning the two removes the most serious threat to validity in this design. See Section 9 for the residual, oppositely-directed bias from acute LGE.

## 6. Exposure definition and the compositional constraint

Segmental mass from cine CMR with manual contouring; AHA 16-segment model excluding the true apex.

- **M_nec** = late gadolinium enhancement mass (g), FWHM threshold prespecified; 5-SD as sensitivity
- **M_stun** = mass of myocardium with wall-motion abnormality (akinesia or dyskinesia) and no LGE (g)
- **M_normal** = total LV mass − M_nec − M_stun

Because the three sum to total LV mass, **they cannot all enter a model with an intercept.** The primary model includes M_nec, M_stun and total LV mass, with M_normal as the omitted reference. Each coefficient is therefore read as *the change in PCWP per 10 g of normal myocardium converted to that compartment*, and the primary contrast is the change per 10 g converted from stunned to necrotic.

Area at risk (T2/T2-STIR mass) is **deliberately not adjusted for**: it is approximately M_nec + M_stun by construction and would induce near-perfect collinearity. Including both compartments already conditions on their sum.

## 7. Estimand (ICH E9(R1) attributes)

| Attribute | Specification |
|---|---|
| Population | First anterior STEMI, TIMI 3 after primary PCI, surviving to 24 h with evaluable paired CMR and PCWP |
| Variable | Mean PCWP (mmHg) at 24 h, end-expiration, mean of three respiratory cycles, transducer at mid-axillary line |
| Exposure contrast | +10 g necrotic versus +10 g stunned myocardium, total LV mass held constant |
| Intercurrent events | Loop diuretic or vasodilator administration — **treatment policy** (retained, cumulative dose as covariate), with a hypothetical "no diuretic" strategy as sensitivity. MCS initiation — excluded from the primary analysis set with Manski-type bounds. Death before 24 h — principal stratum, bounded. Re-infarction or stent thrombosis — treatment policy. New AF — covariate |
| Summary measure | β_nec − β_stun, mmHg per 10 g, with 95% CI and posterior probability |

Note that PCWP, not LVEDP, is the primary variable. LVEDP is a post-A point pressure inflated by the atrial booster pump; mean PCWP is the quantity that governs pulmonary congestion and is the correct target for any emulation strategy. LVEDP and pre-A pressure are co-secondary.

## 8. Precision

Framed as precision on β_nec − β_stun, not as null-hypothesis power. Assumptions, all requiring replacement by pilot estimates:

- Residual SD of PCWP after covariate adjustment, σ = 5 mmHg
- SD(M_nec) = 20 g; SD(M_stun) = 15 g
- Partial correlation r between the two compartments after adjustment: unknown sign

With SE(β_nec − β_stun)² = σ²/[n(1−r²)] × [1/s_nec² + 1/s_stun² + 2r/(s_nec·s_stun)]:

| Partial correlation r | SE β_nec | SE β_stun | SE of difference | 95% CI half-width |
|---|---|---|---|---|
| −0.6 (compartments compete within a fixed risk region) | 0.26 | 0.34 | 0.28 | 0.54 |
| −0.3 | 0.21 | 0.29 | 0.30 | 0.59 |
| 0 | 0.20 | 0.27 | 0.34 | 0.67 |
| +0.3 | 0.21 | 0.29 | 0.41 | 0.79 |
| +0.6 (both scale with territory) | 0.26 | 0.34 | 0.53 | 1.05 |

All values in mmHg per 10 g.

n = 150 therefore yields a 95% CI half-width between roughly 0.5 and 1.1 mmHg per 10 g even under adverse collinearity — adequate against the decision thresholds in Section 10. Enriching recruitment across the full range of perfusion–contraction mismatch improves precision and should be monitored prospectively.

## 9. Confounding, mediation and the DAG

A DAG should be drafted before analysis and published with the protocol. Its two structural points:

**Confounders** of the compartment-to-pressure relation: ischaemic time, collateral grade (Rentrop), pre-infarct angina, heart rate, mean arterial pressure, cumulative diuretic dose, age, sex, hypertension, diabetes, LV mass index, LA volume index, RV involvement.

**Mediators, not confounders.** Microvascular obstruction, intramyocardial haemorrhage (T2*) and extracellular volume lie on the causal path from necrosis to stiffness. Adjusting for them estimates a direct effect and answers a different question. Prespecify both: the **total effect** (unadjusted for MVO/IMH/ECV) as primary, and a mediation analysis with these as mediators as a secondary objective, stating the exposure–mediator interaction and mediator–outcome confounding assumptions explicitly.

**Two measurement-error biases in opposite directions**, both to be reported:
1. Stunned mass at 24–36 h is measured concurrently with the outcome, minimising attenuation of β_stun (Section 5).
2. LGE at 24–36 h is oedema-inflated and overestimates final necrosis, attenuating β_nec and biasing the primary contrast **against** the hypothesis. The 3-month scar mass enters a prespecified regression-calibration sensitivity analysis.

## 10. Analysis

**Frequentist primary.** Multivariable linear regression of 24-hour PCWP on M_nec, M_stun, total LV mass and prespecified covariates. Report β_nec, β_stun and β_nec − β_stun in mmHg per 10 g with 95% CIs. Report VIF; penalised (ridge) estimation as a prespecified collinearity sensitivity analysis. Restricted cubic splines on both compartments, and a test for M_nec × M_stun interaction — is stunned myocardium cheap only when necrosis is small?

**Bayesian co-primary.** Weakly informative priors, β ~ Normal(0, 1.5²) mmHg per 10 g, spanning the physiologically plausible range. Report:

- P(β_nec − β_stun > 1.0 mmHg per 10 g) — necrosis is materially more expensive than stunning
- P(β_stun < 0.5 mmHg per 10 g) — stunned myocardium is haemodynamically cheap, i.e. a 50 g stunned territory adds under 2.5 mmHg
- Full posterior for both coefficients, with prior predictive and posterior predictive checks

Thresholds are proposed, not established, and should be fixed by the investigator group before the first patient. The 0.5 mmHg per 10 g threshold is anchored on roughly 3 mmHg being the smallest difference in mean PCWP plausibly perceptible as a difference in congestion.

**Missing data.** CMR missingness is informative — the sickest are not scanned, so the mechanism is MNAR and multiple imputation under MAR is not appropriate as the primary approach. Complete-case primary analysis; pattern-mixture sensitivity with δ-adjustment across a plausible range (unscanned patients assumed to carry 0–50% greater necrotic mass); full tabulation of the characteristics of the unscanned.

**Competing risk.** Death before the 24-hour window defines a principal stratum. State it rather than conceal it; present Manski bounds over the observed range of PCWP.

## 11. Falsification and the stopping rule

The programme rests on β_stun being small. **If the posterior probability that β_nec − β_stun exceeds 1.0 mmHg per 10 g is below 0.5, the "akinesia is not stiffness" hypothesis is not supported and the downstream pressure–volume loop comparison (Study B) and any pharmacological emulation trial should not be funded.** Writing this down before enrolment is the point.

## 12. Secondary and exploratory analyses

- T2*-defined intramyocardial haemorrhage and ECV as predictors of PCWP, independent of compartment mass
- LA reservoir and pump strain against invasive PCWP and LVEDP, testing whether the correlation reported in takotsubo (r about −0.86, substantially better than E/e') extends to infarction
- Validation of echocardiographic filling-pressure surrogates against invasive measurement in this physiology, given their documented failure in takotsubo (E/e' versus invasive pre-A, r 0.38–0.44; AUC 0.69)
- Mismatch ratio (akinetic mass divided by necrotic mass) as a prespecified effect modifier — the "takotsubo effect" subgroup
- Relation of NT-proBNP to compartment mass and to PCWP, given that in takotsubo BNP exceeds that of matched STEMI while correlating with neither EF nor end-diastolic pressure

## 13. Ethics and regulatory

Application to Etikprövningsmyndigheten. The incremental risk over standard care is the pulmonary artery catheter and the 24–36 hour CMR; both require explicit justification against the mechanistic yield, and the PA catheter dwell time should be the minimum compatible with the 24-hour reading. Deferred consent for index-procedure pressures with confirmatory consent within 24 h. Gadolinium exposure restricted by the eGFR criterion. Prospective registration on ClinicalTrials.gov before first enrolment; statistical analysis plan with the DAG and the Bayesian thresholds finalised and posted before database lock.

## 14. Known weaknesses, stated plainly

1. Observational exposure. The partition of the risk region into necrosis and stunning is not randomised; residual confounding by ischaemic time and collateral supply is the most likely alternative explanation for any coefficient difference. Report an E-value for the primary contrast.
2. Excluding patients on mechanical support truncates the high-PCWP tail and is a selection restriction, not a nuisance; bounds are presented rather than the problem being waived.
3. Single centre. External validity to systems with different ischaemic times is unestablished.
4. PCWP is a mechanistic surrogate. Nothing in this study licenses a claim about congestion, remodelling or mortality.

---

## Source evidence cited in Section 1

Retrieved from PubMed:

- Iannaccone G, et al. Left atrial strain analysis improves left ventricular filling pressures non-invasive estimation in the acute phase of Takotsubo syndrome. *Eur Heart J Cardiovasc Imaging*. 2023;24(6):699-707. [DOI](https://doi.org/10.1093/ehjci/jead045)
- Messas N, et al. Left ventricular mechanics in the acute phase of Takotsubo cardiomyopathy: distinctive ballooning patterns translate into different diastolic properties. *Heart Vessels*. 2020;35(4):537-543. [DOI](https://doi.org/10.1007/s00380-019-01510-1)
- Del Buono MG, et al. Left ventricular end-diastolic pressure predicts in-hospital outcomes in takotsubo syndrome. *Eur Heart J Acute Cardiovasc Care*. 2021;10(6):661-667. [DOI](https://doi.org/10.1093/ehjacc/zuab028)
- Dayco JS, et al. Correlation between echocardiographic diastolic parameters and invasive measurements of left ventricular filling pressure in patients with Takotsubo cardiomyopathy. *J Am Soc Echocardiogr*. 2023;36(5):490-499. [DOI](https://doi.org/10.1016/j.echo.2022.11.007)
- Redfors B, Shao Y, Ali A, Sun B, Omerovic E. Rat models reveal differences in cardiocirculatory profile between Takotsubo syndrome and acute myocardial infarction. *J Cardiovasc Med*. 2015;16(9):632-638. [DOI](https://doi.org/10.2459/JCM.0000000000000088)
- Qiu Q, et al. Discrepant myocardial microvascular perfusion and mechanics after acute myocardial infarction: characterization of the "Tako-tsubo effect" with real-time myocardial perfusion contrast echocardiography. *Int J Cardiol*. 2019;276:1-7. [DOI](https://doi.org/10.1016/j.ijcard.2018.09.114)
- Lei J, et al. "Takotsubo effect" in patients with ST segment elevation myocardial infarction. *Eur Heart J Acute Cardiovasc Care*. 2020;9(7):711-720. [DOI](https://doi.org/10.1177/2048872620926680)
- Ahmed KA, Madhavan M, Prasad A. Brain natriuretic peptide in apical ballooning syndrome (Takotsubo/stress cardiomyopathy): comparison with acute myocardial infarction. *Coron Artery Dis*. 2012;23(4):259-264. [DOI](https://doi.org/10.1097/MCA.0b013e3283526a57)
- Basso C, Rizzo S, Thiene G. The metamorphosis of myocardial infarction following coronary recanalization. *Cardiovasc Pathol*. 2010;19(1):22-28. [DOI](https://doi.org/10.1016/j.carpath.2009.06.010)
