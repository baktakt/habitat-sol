# Simplified Water-Electrolyser Architectures for Long-Duration Life Support

**Evidence label:** Established comparative engineering analysis; flight reliability and Mars-surface performance remain plausible extrapolation
**Last checked:** 2026-12-04
**Author:** Habitat Sol research scan
**Scope:** What a 2026 equivalent-system-mass comparison establishes about candidate oxygen-generation electrolysers for Mars transit and surface operations.

## Short answer

A 2026 engineering study compared NASA's Advanced Oxygen Generation Assembly concept with three less mature water-electrolyser architectures. Its truncated equivalent-system-mass model found roughly 100–200 kg savings and about a twofold calculated improvement in system mean time between failures for the simplified candidates, but those gains depend on removing auxiliary components whose functions, safety, and reliability have not yet been validated in relevant flight and Mars environments.

## What we know

- **Simplifying the balance of plant dominated the modeled savings.**
  - **Evidence:** Raman and Brinkert compared an Advanced Oxygen Generation Assembly (AOGA) with a magnetohydrodynamic OGA (MOGA), capillary-fed OGA (COGA), and static vapour-feed electrolyser (SVFE). Across low-Earth-orbit, lunar-transit, and Mars-transit profiles, the three simplified concepts reduced total equivalent system mass (ESM) by approximately 100–200 kg relative to AOGA; COGA was lowest in the study's model. [1,2]
  - **Conditions / limits:** This was a comparative model, not an integrated endurance or flight test. The analysis covered electrolyser-stack volume, power, and cooling but omitted the complete assembly volume, auxiliary power and cooling, crew time, and some poorly documented orbital-replacement-unit (ORU) data.

- **Removing components improved calculated reliability and reduced modeled spares.**
  - **Evidence:** Excluding the hydrogen sensor, the study calculated about a twofold increase in cumulative mean time between failures for MOGA, COGA, and SVFE because their architectures can omit selected pumps, filters, and oxygen-outlet hardware. For a 450-day Mars-transit phase at a target reliability of 99%, the model assigned two pump ORU spares, four fluoride-removal-filter spares, and two oxygen-outlet ORU spares where those components remained necessary. [1]
  - **Conditions / limits:** Component deletion is not demonstrated reliability. The result uses available failure-rate assumptions, and the proposed systems lack the operational history needed to verify actual failure distributions, common-cause failures, sensor needs, and maintenance burden.

- **The candidate architectures make different physical and safety trades.**
  - **Evidence:** MOGA uses a magnetic Lorentz force for gas–liquid separation; COGA uses capillary feeding; and SVFE feeds water vapour to a proton-exchange-membrane system. The alkaline MOGA and COGA concepts require concentrated potassium hydroxide and an electrolyte-maintenance ORU, while the PEM-based AOGA and SVFE avoid that electrolyte-handling hazard and may permit safer partial-load operation. [1]
  - **Conditions / limits:** The paper identifies architectural trade-offs rather than selecting a qualified oxygen generator. Hardware maturity, materials life, gas purity, fault containment, controls, and safe cabin integration differ between candidates.

- **A Mars-transit design is not automatically a Mars-surface design.**
  - **Evidence:** The authors note that gravity can overcome the magnetically induced separation force used by MOGA, potentially preventing direct use on the Martian surface without modification. They also identify standby behaviour and partial-load safety as relevant when equipment is used across transit, orbit, and surface phases. [1]
  - **Conditions / limits:** Mars-gravity operation was not demonstrated. Performance and failure rates still require testing in relevant gravity, duty-cycle, and environmental conditions.

- **Dry hardware mass dominated this study's long-duration Mars ESM result.**
  - **Evidence:** Under the paper's Mars mission equivalency factors, dry system mass contributed more than 90% of total ESM, while modeled cooling contribution was the smallest factor. The authors therefore suggest that larger electrode areas operated at lower current density, or less efficient but more stable and locally replaceable materials, could be system-level trades worth testing. [1]
  - **Conditions / limits:** This is a result of the paper's truncated ESM boundaries and equivalency factors, not a universal rule that power and heat rejection are negligible in a real habitat.

## Constraints and uncertainties

- The three simplified candidates remain developmental; none of the reported mass or reliability advantages constitutes flight qualification.
- ESM combines unlike burdens into one planning metric. A lower modeled ESM does not by itself establish safer oxygen supply, better maintainability, acceptable oxygen purity, or lower mission risk.
- The analysis omits crew time and does not fully model auxiliary electronics, sensors, safety mechanisms, plumbing, complete assembly volume, or all power and cooling loads.
- Reliability estimates based on component MTBF do not capture every common-cause, software, contamination, material-aging, or maintenance-induced failure.
- The paper explicitly calls for relevant-environment testing and suggests that carrying more than one electrolyser type with shared parts may be worth studying as protection against unknown design flaws.

## Operational implications

- Treat oxygen electrolysis as an assembly of reactor, phase separator, pumps or passive feeds, purification, sensors, controls, thermal management, and replaceable parts—not just an electrolyser stack.
- Reducing component count can lower logistics and maintenance burden, but every deleted component function must be demonstrated elsewhere in the architecture.
- A settlement or mission spanning transit and Mars surface gravity may need different phase-separation hardware, a modified common design, or separate oxygen-generation units.
- Store oxygen reserves and retain degraded or backup operating modes until endurance tests establish actual reliability; calculated MTBF is not an emergency buffer.

## Habitat Sol canon implications

- No canon change is implied. The evidence supports mature, maintained oxygen-generation infrastructure with visible spares, monitoring, and redundancy rather than a maintenance-free closed loop.

## Sources

1. Raman, A. and Brinkert, K., *Designing electrochemical reactors for long-term space missions*, Faraday Discussions (2026). https://doi.org/10.1039/d6fd00130k ; publisher article: https://pubs.rsc.org/fd/article/doi/10.1039/d6fd00130k/1384447/Designing-electrochemical-reactors-for-long-term . Accessed 2026-12-04.
2. U.S. National Library of Medicine, PubMed record PMID 43075732, including publisher abstract and bibliographic metadata. https://pubmed.ncbi.nlm.nih.gov/43075732/ . Accessed 2026-12-04.
