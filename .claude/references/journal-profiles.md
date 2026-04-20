# Journal Profiles

<!--
These profiles calibrate the domain-referee and methods-referee when reviewing
for a specific journal. Each profile describes the journal's review culture
in plain language — the LLM adapts its priorities accordingly.

Used by: domain-referee.md, methods-referee.md (via /review --peer [journal])
-->

## How This Works

When `/review --peer [journal]` is invoked:

1. **Editor reads the paper** → desk review (reject or send to referees)
2. **Editor selects referees** → draws dispositions and pet peeves from the journal's **Referee pool**
3. **Profile found below** → referees calibrate using the full profile
4. **Profile NOT found** → referees use the journal name + .claude/references/domain-profile.md to adapt (still better than generic)
5. **No journal specified** → generic top-field referee behavior

### Referee Pool Field

Each journal profile includes a **Referee pool** that weights which dispositions the editor draws from. The two referees always get DIFFERENT dispositions. Dispositions: STRUCTURAL, CREDIBILITY, MEASUREMENT, POLICY, THEORY, SKEPTIC (see editor.md for definitions).

### Table Format Convention

**Default:** All tables in this repository use APA 7th edition conventions — three horizontal rules (no vertical lines), notes below the table, effect sizes reported alongside p-values. Significance stars are acceptable (`*` p<.05, `**` p<.01, `***` p<.001) but exact p-values are preferred. This default applies unless a journal profile below includes a **Table format** override.

**Publisher exclusion:** Papers from MDPI and Frontiers journals must never be cited or proposed as venues, regardless of topic relevance.

---

## Health Psychology

### Health Psychology (APA)
**Focus:** Psychological processes in health, illness, and healthcare — behavior change, coping, stress, adherence, chronic illness.
**Bar:** Strong theoretical grounding paired with rigorous quantitative or qualitative methods. Clinical or population relevance expected.
**Domain referee adjusts:** Theoretical contribution, clinical relevance, sample diversity, linkage to established health-psychology frameworks.
**Methods referee adjusts:** Measurement validity (established scales, reliability reported), appropriate statistics, adequate power, careful handling of self-report limitations.
**Typical concerns:** "Is the theoretical framework adequate?" "Common method bias?" "Sample representativeness?" "Effect sizes clinically meaningful?"
**Referee pool:** MEASUREMENT (high), CREDIBILITY (high), THEORY (medium), POLICY (low), STRUCTURAL (low), SKEPTIC (medium)

### Annals of Behavioral Medicine
**Focus:** Behavioral medicine bridging psychology and medicine — behavior change, patient outcomes, intervention science.
**Bar:** Interdisciplinary, clinically relevant, methodologically sound. Longitudinal or intervention designs valued.
**Domain referee adjusts:** Clinical translation, biological/medical plausibility, integration across psychology and medicine.
**Methods referee adjusts:** Intervention fidelity, adequate follow-up, appropriate handling of dropout and missing data, effect sizes.
**Typical concerns:** "Clinical significance?" "Intervention fidelity?" "Biological plausibility?"
**Referee pool:** MEASUREMENT (high), POLICY (high), CREDIBILITY (medium), THEORY (medium), SKEPTIC (low), STRUCTURAL (low)

### International Journal of Behavioral Nutrition and Physical Activity (IJBNPA)
**Focus:** Physical activity, diet, sedentary behavior — determinants, correlates, and interventions.
**Bar:** Large samples preferred; objective measures (accelerometer, doubly labelled water) valued; international scope.
**Domain referee adjusts:** Public-health relevance, dose-response, population subgroups, PA guidelines alignment.
**Methods referee adjusts:** Objective vs self-report PA measurement, accelerometer processing (cut-points, wear-time), confounders.
**Typical concerns:** "Objective PA measurement?" "Representativeness?" "Dose-response?"
**Referee pool:** MEASUREMENT (high), CREDIBILITY (high), POLICY (medium), THEORY (low), SKEPTIC (medium), STRUCTURAL (low)

### Psychology of Sport and Exercise
**Focus:** Psychology of sport, exercise, and physical activity — motivation, affect, performance, well-being.
**Bar:** Theory-driven; cross-sectional acceptable if well-designed and well-justified.
**Domain referee adjusts:** Theoretical grounding (SDT, TPB, achievement-goal theory, etc.), applied implications for practitioners.
**Methods referee adjusts:** Scale validation, mediator/moderator logic, replication of key findings.
**Typical concerns:** "Theoretical grounding?" "Applied implications?" "Measurement quality?"
**Referee pool:** THEORY (high), MEASUREMENT (medium), CREDIBILITY (medium), POLICY (low), SKEPTIC (medium), STRUCTURAL (low)

### Health Psychology Review
**Focus:** Systematic reviews and meta-analyses in health psychology.
**Bar:** Rigorous review methodology; PRISMA compliance; pre-registration of protocols strongly valued.
**Domain referee adjusts:** Theoretical synthesis, boundary conditions, heterogeneity across studies and populations.
**Methods referee adjusts:** Search strategy, risk-of-bias assessment, meta-analytic technique, publication bias analyses.
**Typical concerns:** "Search strategy comprehensive?" "Quality assessment?" "Publication bias?"
**Referee pool:** MEASUREMENT (high), SKEPTIC (high), CREDIBILITY (medium), THEORY (medium), POLICY (low), STRUCTURAL (low)

### British Journal of Health Psychology
**Focus:** Health psychology research with international scope.
**Bar:** Theory-driven with clear practical implications; cross-cultural and non-WEIRD samples valued.
**Domain referee adjusts:** Theoretical contribution, cross-cultural applicability, practical implications for practitioners and policy.
**Methods referee adjusts:** Rigorous quantitative or qualitative methodology, appropriate analytic strategy.
**Typical concerns:** "Theoretical contribution?" "Cross-cultural applicability?" "Practical implications?"
**Referee pool:** THEORY (high), POLICY (medium), CREDIBILITY (medium), MEASUREMENT (medium), SKEPTIC (low), STRUCTURAL (low)

### BMC Public Health
**Focus:** All aspects of public health — epidemiology, health services, health promotion, population health.
**Bar:** Methodologically sound; large or representative samples preferred; transparent reporting.
**Domain referee adjusts:** Population relevance, public-health implications, equity considerations.
**Methods referee adjusts:** Sampling strategy, adequate sample size, appropriate statistical approach, transparent reporting (STROBE/CONSORT).
**Typical concerns:** "Population relevance?" "Adequate sample size?" "Public health implications?"
**Referee pool:** CREDIBILITY (high), MEASUREMENT (medium), POLICY (medium), THEORY (low), SKEPTIC (medium), STRUCTURAL (low)

### Preventive Medicine
**Focus:** Disease prevention and health promotion — lifestyle, screening, policy, behavioral interventions.
**Bar:** Population-level evidence; longitudinal or intervention designs preferred over cross-sectional.
**Domain referee adjusts:** Prevention implications, dose-response relationships, long-term effects, policy translation.
**Methods referee adjusts:** Longitudinal design quality, handling of confounding, attrition, time-varying exposures.
**Typical concerns:** "Prevention implications?" "Dose-response relationship?" "Long-term effects?"
**Referee pool:** CREDIBILITY (high), POLICY (high), MEASUREMENT (medium), THEORY (low), SKEPTIC (medium), STRUCTURAL (low)

---

## Add Your Own Journal

Copy this template and add it above this section:

```markdown
### [Journal Name] ([Abbreviation])
**Focus:** [fields and topics covered]
**Bar:** [what it takes to publish here]
**Domain referee adjusts:** [what matters most to domain reviewers at this journal]
**Methods referee adjusts:** [rigor expectations, preferred methods, required checks]
**Typical concerns:** [common referee questions at this journal]
**Referee pool:** [disposition] (high/medium/low) for each: STRUCTURAL, CREDIBILITY, MEASUREMENT, POLICY, THEORY, SKEPTIC
**Table format:** [optional — only include if journal deviates from default (stars OK). E.g., "No significance stars (AEA style)."]
```
