# Fold-to-Read Lateral Flow Lanes That Sum Faint LDH Bands for Sub-Dollar Malaria Testing

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Infectious Disease Control](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=infectious-disease-control)

---

### Why We Invented This Technology
Docket: open problem #12690 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Malaria tests that detect HRP2 miss parasites that have deleted the gene. LDH tests avoid this but often produce lines too faint to see. This invention splits one 40 µL fingerprick across eight identical short strip lanes on a clear card. The user reads the open card, then folds it like an accordion into a glycerol-filled sleeve. The membranes turn translucent, and eight individually invisible bands overlap into one visible bar for pan-malaria, *P. falciparum* or *P. vivax*. Light does the summing, so no reader or power is needed. A federated calibration loop sets each lot's printed cutoff from local results without shipping blood. Estimated ex-works cost is US$0.62–0.91.

## Background & Prior Work
Plasmodium LDH is essential to blood-stage metabolism, so parasites cannot easily delete it. LDH strips are nevertheless limited by small blood volumes (typically about 5 µL) and faint lines. Published remedies include [laser-machined membrane constraints](https://www.nature.com/articles/s41598-024-74407-3), [thermal readout](https://www.nature.com/articles/s41598-022-07963-1) and [isotachophoresis](https://arxiv.org/pdf/1410.3771).

Index-clearing of nitrocellulose is known. It has been used for [plasmonic scattering readout](https://www.researchgate.net/publication/390637130_Lateral_flow_immunoassay_using_plasmonic_scattering) against a dark backing and for [chemiluminescence](https://link.springer.com/article/10.1007/s00604-025-07106-z). [Parallel isolated channels](https://patents.google.com/patent/EP2955519B1/en) are also known, for multiplexing. Those works clear a single layer or keep the lanes separate. Here, replicate lanes run the same sample, are folded into register, and are cleared together so that their absorbances add over a white backing.

## Competitive Landscape & Strategic Edge
Manufacturers such as Abbott/Bioline and Rapigen sell LDH-containing malaria tests. Improvement effort has centred on better antibodies, brighter labels and electronic readers. The blind spot is geometric: a strip spreads its label over an area, while the eye responds to contrast per unit area. Adding blood to one strip slows flow and increases haemoglobin staining. Widening the strip adds label without adding contrast. Folding converts extra width into optical depth after the flow is finished, so capacity and contrast are no longer in conflict. The design uses commodity gold, antibodies, nitrocellulose and polyester, and runs on existing dispensing and lamination lines. It can also adopt any better LDH antibody pair later.

## Core Concept
**Card and tray.** A 40 × 25 mm sheet of nitrocellulose (about 100 µm thick, 95–140 s/4 cm grade) is bonded with clear adhesive to a 50 µm polyester carrier. Kiss-cutting removes 1 mm strips of membrane to leave eight lanes, each 4 mm wide on a 5 mm pitch. The carrier is scored in alternating directions along the 1 mm gaps, parallel to flow. Capture stripes are dispensed across the whole sheet before cutting. Because the folds run perpendicular to the stripes, the stripes fall into register automatically; target misalignment is ≤0.3 mm. The sample pad, conjugate pads and shared absorbent bar (≥1 mL capacity) stay in the plastic tray, so only the thin card is lifted and folded.

**Chemistry.** Each lane carries three capture bands, 3 mm long along the flow:
- Anti-*P. falciparum* LDH at 5–8 mm
- Anti-*P. vivax* LDH at 10.5–13.5 mm
- Pan-Plasmodium LDH at 16–19 mm

A 1 mm control line sits at 22 mm. Broad bands limit blurring through the folded stack. Capture antibody is loaded at about 1 µg per cm of stripe per mm of band length. The label is 40 nm gold carrying pan-LDH detector antibodies. Two non-competing detector clones alternate between lanes, so a clone-specific artefact affects only half of them. Conjugate is dried in 5% trehalose, 5% sucrose and 1% BSA, with heterophile blockers, and packed in foil with desiccant.

**Procedure.**
1. Mix 40 µL of fingerprick blood into 400 µL of lysis buffer (PBS, 1% Triton X-100, 0.5% casein). Empty it along the tray slot, giving about 55 µL per lane, of which 5 µL is blood.
2. When the slot drains, add 400 µL of the same buffer without blood as a wash.
3. At about 20 minutes, check that all eight control lines are present, then read the open lanes.
4. Lift out the card, fold it, and press it into a clear sleeve with a white rear wall, prefilled with 0.5 mL of 85% glycerol. Wait two minutes and compare each bar with its printed reference shade.

**Why folding works.** Dry nitrocellulose (refractive index about 1.51) is opaque because its pores hold air. Scattering strength varies roughly with the square of the index mismatch. Glycerol at a conservative final pore index of 1.41 reduces that term from about 0.26 to 0.01, more than 20-fold. Eight cleared layers therefore scatter less than one dry layer. Glycerol also fills the gaps between leaves, removing air-gap reflections. Bar contrast is:

C = 1 − 10^(−M·Σ ODᵢ)

ODᵢ is the single-pass optical density of lane i. M is the path factor over the white wall: 2 for a perpendicular double pass, 4 in the ideal diffuse limit, and assumed here to be 2.5.

**Worked estimate at 2 ng/mL LDH in blood.** Each lane receives 10 pg, or about 4.3 × 10⁷ tetramers. Assume 5% are captured and labelled per mm of band. That gives 5.4 × 10⁷ particles/cm². With an extinction cross-section of 3.2 × 10⁻¹¹ cm², ODᵢ is about 7.5 × 10⁻⁴. One layer gives about 0.4% contrast, which is invisible. Eight layers give about 3.4%, above an assumed 2% visibility limit. At 3 ng/mL the bar reaches about 5%, a more realistic level for reliable reading against a 3% reference.

**Federated aggregation inside the card.** Each lane acts as a client. It processes its own share of blood, keeps its own matrix residue, and contributes only one number, ODᵢ, to an equally weighted sum. The approach borrows from seismic array stacking, used in earthquake detection: a common signal grows as N, while independent noise grows as √N. A clipping rule limits rogue lanes. A lane whose band is invisible when open contributes less than about 2% contrast, below the usual 3% cutoff, so one hidden artefact cannot create a positive alone.

| Open-card reading, per band | Action |
|---|---|
| Visible in 3–8 lanes | Positive for that band |
| Visible in 1–2 lanes | Suspected lane fault; repeat with a new card |
| Visible in none | Fold; positive if the bar is at least as dark as its reference |

All cards are folded unless every band is already resolved. A pan bar alone means "malaria, species unresolved". Falciparum and vivax bars together mean suspected mixed infection.

**Federated aggregation between lots.** The card sums but does not learn; learning happens in lot calibration. Each of five or more national laboratories tests at least 200 local PCR-negative bloods, plus local low-positive samples, against reference shades g of 2.5, 3, 3.5, 4 and 5% contrast. The algorithm is:
1. Site k fits logit p(g) = aₖ + bₖg, where p is the probability that a negative sample is called positive. It fits a matching model for low positives.
2. It transmits only aₖ, bₖ, their standard errors and nₖ.
3. The coordinator averages coefficients with weights wₖ = min(nₖ, 500)/Σmin(nⱼ, 500) and returns them for 3–5 further local fitting rounds.
4. For each band, it selects the lightest shade whose pooled upper 95% false-positive bound is ≤2% and whose worst-site rate is ≤4%.
5. It rejects the lot if low-positive sensitivity then misses specification.

The chosen shade is printed on the next lot's sleeves. It never changes in the field.

## Physics & Logical Feasibility
Folding creates no signal. It moves label already captured across eight lanes into one line of sight. Gain is therefore capped at eight against an identical cleared layer. Against an ordinary dry strip, whose scattering already lengthens the light path, about six-fold is a reasonable estimate.

Stacking also multiplies nonspecific binding, which becomes the true limit. Keeping background at or below 1% contrast requires ≤1.6 × 10⁷ stray particles/cm² per lane. Residual haemoglobin must be ≤2 µg per lane, about 0.3% of the input. That would add an even tint of about 0.035 OD, not a false bar. Glycerol needs only seconds to a few minutes to diffuse through 100 µm of membrane. Critical assumptions are the 5% capture yield, the 2% visibility limit and complete bubble removal.

## Implementation Readiness & Key Constraints
All materials are commercially available; only their arrangement is new. A plausible 24-month plan is:
- **Months 0–4:** fold and clear cards striped with known gold densities; confirm additivity and the visibility limit.
- **Months 4–9:** screen antibody pairs, primarily for low background. Stop if stray binding exceeds specification.
- **Months 9–14:** freeze the design, pilot reel-to-reel production and start 40 °C and 45 °C stability studies.
- **Months 14–24:** run multi-country evaluation, federated calibration and regulatory submission.

Estimated development cost is US$8–15 million, far below the ceiling. The main engineering dependencies are even flow across eight lanes (target variation ≤15%), clean carrier scoring and leak-free sleeves. Prequalification review may extend beyond month 24.

## Utility & Purpose
The test is for patients whose infections are missed because their parasites lack HRP2/3, and for non-falciparum infections that HRP2 tests cannot detect. It suits community health workers, rural clinics and drug shops without electricity or refrigeration. Workers keep the familiar blood, buffer and wait sequence, then add a fold and a shade comparison. Results take about 25 minutes, within one visit. Because each species band gains the same stacking benefit as the pan band, species information should persist closer to the detection limit. This matters for vivax relapse treatment, which requires separate G6PD safety checks.

## Potential Applications & Impact
The first product would be a three-band malaria test. The same card could carry other antigens where faint lines cause missed cases, such as tuberculosis lipoarabinomannan, cryptococcal antigen or filarial antigen. Laboratories could use folding cards to compare antibody pairs without buying strip readers.

The wider effect is a new design variable. Developers could trade lane count against blood volume and cost instead of depending solely on better labels. The calibration loop could also let countries influence test cutoffs while retaining their specimens and patient data. Better LDH tests would reduce the pressure to keep using HRP2-only products where deletions are spreading. Open publication would allow regional manufacturers to adopt the format.

## Market/Adoption Feasibility (If Applicable)
Estimated unit costs at 20 million or more tests per year are:

| Item | US$ |
|---|---|
| Membrane | 0.10–0.15 |
| Capture antibodies (about 36 µg) | 0.05–0.11 |
| Gold conjugate | 0.05–0.07 |
| Carrier and pads | 0.06–0.08 |
| Tray and sleeve | 0.10–0.13 |
| Buffers | 0.06–0.08 |
| Lancet and pipette | 0.05–0.07 |
| Pouch and desiccant | 0.05–0.07 |
| Labour and quality control | 0.10–0.15 |
| **Total** | **0.62–0.91** |

These are planning estimates, not quotations, and exclude freight and distributor margin. Two qualified suppliers per antibody would reduce supply risk. Shade updates would stay within a range agreed in advance with regulators under a change-control protocol, avoiding a new design with every lot. Buyers can use existing procurement channels.

## Risk & Counterarguments
The strongest objection is that background may stack as efficiently as signal; if so, folding yields little and development should stop. Trapped bubbles, incomplete clearing or poor registration could hide weak bars. Judging a 3% shade is difficult in dim light or with impaired vision, so reader studies must include real field users. Forty microlitres may be hard to obtain from infants. Folding a wet card adds blood exposure, so gloves, dry grip tabs and sealed disposal are needed. *P. knowlesi* LDH can cross-react with some species antibodies. LDH may persist briefly after treatment. Very low-density infections will still be missed, so a negative result must not override strong clinical suspicion.

## Open Questions & Future Research Directions
Key questions are how closely real stacks follow additive absorbance, which lane count gives the best value, and how background correlates between lanes. Studies should relate LDH concentration to parasite density across strains and stages; design goals are at least 95% detection at 200 parasites/µL, then at 50. Both need clinical proof. Carbon or 80 nm gold labels may raise contrast, although scattering and slower diffusion need checking. A six-lane version could reduce blood volume for children. An optional phone photograph could support training or surveillance but should never be required. Researchers should also test whether federated cutoffs outperform one centrally chosen shade across regions with different blood backgrounds.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis of known materials. The closest art found is index-cleared nitrocellulose for [scattering](https://www.researchgate.net/publication/390637130_Lateral_flow_immunoassay_using_plasmonic_scattering) or [luminescent](https://link.springer.com/article/10.1007/s00604-025-07106-z) readout, and [multi-channel membranes](https://patents.google.com/patent/EP2955519B1/en). Neither was found to describe this combination: replicate lanes sharing one specimen, folds perpendicular to continuous capture bands, joint clearing over a white wall, and an open-then-folded reading that limits any single lane's influence. The federated printed-shade calibration is an additional distinction. Unlike the sibling designs, it uses neither releasable capture nor a multicolour spot array. Searches were limited and relied on excerpts, so a formal freedom-to-operate and novelty search remains necessary.

## References & Prior Art Checks
**From recall:**
- Ellerbee et al., *Analytical Chemistry*, 2009 (light transmission through paper devices)
- Blanco & Fournier, 2003, and Savo et al., *Science*, 2017 (invariant mean path length)
- McMahan et al., 2017 (federated averaging)

**Found by search:** items linked above, plus those below.

**Prior art searched** (three searches; excerpts reviewed, not full texts):

1. *"lateral flow immunoassay nitrocellulose membrane refractive index matching optical clearing transparent stacked layers test line signal enhancement limit of detection"*
   - [Plasmonic scattering assay](https://www.researchgate.net/publication/390637130_Lateral_flow_immunoassay_using_plasmonic_scattering)
   - [Transparent-membrane chemiluminescence](https://link.springer.com/article/10.1007/s00604-025-07106-z)
   - [Laser-constrained membrane](https://www.nature.com/articles/s41598-024-74407-3)
   - [Thermometric assay](https://www.nature.com/articles/s41598-022-07963-1)
   - [Isotachophoresis](https://arxiv.org/pdf/1410.3771)
2. *"folded or stacked multiple lateral flow strips superimposed test lines cumulative absorbance signal origami immunoassay parallel lanes patent"*
   - [EP2955519B1](https://patents.google.com/patent/EP2955519B1/en), isolated parallel channels
   - [US11549943B2](https://patents.google.com/patent/US11549943/en), partitioned assays, including repeats
   - [US 8,580,572](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8580572), folded absorbent pad
3. *"stacking multiple layers paper analytical device increases optical path length absorbance transmittance colorimetric sensitivity folded transparent layers "Beer-Lambert" immunoassay malaria pLDH"*
   - [US 5,431,880](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5431880), transmittance and path length
   - [PfLDH aptamer paper device](https://malariajournal.biomedcentral.com/articles/10.1186/s12936-022-04187-6)
   - [3D paper malaria immunoassay](https://www.researchgate.net/publication/359293005_Automated_Immunoassay_Performed_on_a_3D_Microfluidic_Paper-Based_Device_for_Malaria_Detection_by_Ambient_Mass_Spectrometry), read by mass spectrometry

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/fold-to-read-lateral-flow-lanes-that-sum-faint-ldh-bands-for-sub-dollar-malaria-testing)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-fold-to-read-lateral-flow-lanes-that-sum-faint-ldh-bands-for-sub-dollar-malaria-testing)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-fold-to-read-lateral-flow-lanes-that-sum-faint-ldh-bands-for-sub-dollar-malaria-testing)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Fold-to-Read-Lateral-Flow-Lanes-That-Sum-Faint-LDH-Bands-for-Sub-Dollar-Malaria-Testing.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Fold-to-Read-Lateral-Flow-Lanes-That-Sum-Faint-LDH-Bands-for-Sub-Dolla.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Fold-to-Read-Lateral-Flow-Lanes-That-Sum-Faint-LDH-Bands-for-Sub-Dol.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/yPBizKzoXeylN1BHSBpIBJ6kcL8a9eN5gMa3IjT7MeM)
- [View Implementation Guide on Arweave](https://arweave.net/7XoaeQ6heIPNxUxwmhmRJHimiBc4GG4iM7xOtRuJ4EA)

**Suggested Citation:**
> Unpatentable.org (2026). *Fold-to-Read Lateral Flow Lanes That Sum Faint LDH Bands for Sub-Dollar Malaria Testing.* Defensive Publication Series.
> https://unpatentable.org/innovation/fold-to-read-lateral-flow-lanes-that-sum-faint-ldh-bands-for-sub-dollar-malaria-testing

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Infectious Disease Control",
  "published": "2026-12-25",
  "arweave_main_tx": "yPBizKzoXeylN1BHSBpIBJ6kcL8a9eN5gMa3IjT7MeM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "7XoaeQ6heIPNxUxwmhmRJHimiBc4GG4iM7xOtRuJ4EA",
  "value_unlocked": "$0.68B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
