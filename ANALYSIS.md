<!-- Generated from reproduction_package/results/descriptive_report.md by `python code/analyze.py --sync-github`; do not edit this mirror by hand. -->

# HomoSite: descriptive analysis of the site and species-morphology compilation

**Analysis date:** 2026-12-22 · **script:** `reproduction_package/code/analyze.py` · **seed:** `20261222` · **permutations:** 20000 · **bootstrap:** 5000

This report describes the current HomoSite tables: the locality compilation and the companion species-morphology long table. Every number below is computed from these two inputs at the hashes listed in §11. The report is descriptive: it summarises coverage, distributions, intervals and species-level contrasts in the assembled data.

## 1. Scope and analysis units

- **Site table:** 1,744 locality records; **448** have a taxon string containing *Homo*. Types: 503 fossil and 1,241 lithic records. Sources: 1,418 F. Clark Howell Human Origins Locality Data Collective, 157 Paleobiology Database and 169 curated literature records.
- **Morphology table:** 1,008 records for 28 species in 15 feature systems: 840 `reported` and 168 `no_data`. 367 records (36.4%) are explicitly labelled species means.
- **Site ages are intervals.** The primary descriptive age is the arithmetic midpoint `(age_min + age_max) / 2`; the reported youngest and oldest endpoints are alternative summaries. A point age has zero-width interval.
- **Morphology records are published statements, not independent specimens.** A record may be a single measurement, a range, a series or a species mean. For trait summaries a species value is the median of its numeric trait records and species are the comparison unit.
- **Trait extraction is conservative.** 1,032 numeric values are parsed from 793 records into 119 named traits. Composite statements are split only where the value labels the component (MD/BL, MD/LL, AET/RET). Ranges use their midpoint and ± values their centre; one ECV lower-bound record is excluded from trait values. A trait enters the descriptive clade contrast when at least six species have a value and at least two clades contribute at least two species.
- **Free-text fields.** `geology` and `fossils` are open text and are not converted into quantitative variables here. Taxon counts use the `taxon` field only. Site coverage and provenance fields (`refs`, `url`, `age_note`, `molecular`) are summarised as recorded.

## 2. Site inventory

| Item | Value |
| --- | --- |
| Localities | 1,744 |
| Homo-containing localities | 448 (440 fossil · 8 lithic) |
| Sources | F. Clark Howell 1,418 · PBDB 157 · curated 169 |
| Site type | lithic 1,241 · fossil 503 |
| Molecular evidence | 77 records (59 aDNA · 15 proteome · 3 both); 69 in Homo-containing records |
| References | 1,688 records with ≥1 reference · 56 without |
| URL recorded | 1,419 |
| `age_note` present | 232 |
| Taxon field non-empty | 525 of 1,744 |

Coordinates span -42.85° to 71.87° latitude and -159.78° to 159.93° longitude; 83.0% of records are in the northern hemisphere. The most represented 10° latitude band is 40–50°N (601 records), followed by 50–60°N and 30–40°N. Latitude-band counts are in `tables/site_latitude_bands.csv`.

![Site inventory](images/fig-site-inventory.png)

*Figure 1. Site-record counts by source, site type, molecular-evidence field and reference completeness.*

## 3. Taxonomy

Among the 448 Homo-containing records, **403** match at least one of the named-species patterns, **42** mention more than one named species and **45** do not match a named species. The named-species mentions are non-exclusive: 449 mentions across 13 names.

| taxon | localities |
| --- | --- |
| Homo sapiens | 193 |
| Homo neanderthalensis | 114 |
| Homo erectus s.l. | 56 |
| Homo heidelbergensis | 37 |
| Homo longi | 22 |
| Homo habilis | 13 |
| Homo rudolfensis | 3 |
| Homo ergaster | 3 |
| Homo antecessor | 2 |
| Homo floresiensis | 3 |
| Homo luzonensis | 1 |
| Homo naledi | 1 |
| Homo rhodesiensis | 1 |
| Unresolved / early Homo | 45 |

![Taxon mentions](images/fig-taxon-counts.png)

*Figure 2. Named-taxon mentions in Homo-containing locality records (not mutually exclusive). A record that names more than one species contributes to each name.*

## 4. Age structure

All 1,744 records span reported bounds of **0.002–7.2 Ma** and have a midpoint median of **38.4 ka** (IQR 27.5–112.6 ka). The 448 Homo-containing records span **0.002–3.67 Ma** and their midpoint median is **90.5 ka** (IQR 41.1–354.8 ka).

| age_definition | n | median_ka | q25_ka | q75_ka | share_lt_0.1_ma | share_ge_1.0_ma |
| --- | --- | --- | --- | --- | --- | --- |
| youngest_reported_bound | 448 | 62.5 | 33.21 | 300 | 0.5647 | 0.1406 |
| interval_midpoint | 448 | 90.5 | 41.13 | 354.8 | 0.5089 | 0.1473 |
| oldest_reported_bound | 448 | 109.5 | 45 | 394 | 0.4487 | 0.154 |

Our primary Homo midpoint summary is 90.5 ka; the youngest-bound median is 62.5 ka and the oldest-bound median is 109.5 ka. 60 of 448 intervals are point ages. The median interval width is **25.0 ka** (IQR 4.0–100.0 ka; maximum 2.27 Ma). 50.9% of Homo midpoints are younger than 100 ka and 14.7% are at least 1 Ma.

| subset | n | midpoint_median_ka | midpoint_q25_ka | midpoint_q75_ka |
| --- | --- | --- | --- | --- |
| All records | 1744 | 38.37 | 27.49 | 112.6 |
| Homo-containing | 448 | 90.5 | 41.13 | 354.8 |
| Fossil sites | 503 | 120 | 44.27 | 1000 |
| Lithic sites | 1241 | 33.16 | 25.27 | 47.45 |
| Homo fossil | 440 | 91.82 | 41.27 | 360.2 |
| Homo lithic | 8 | 55 | 26.13 | 175 |

The fossil/lithic difference is descriptive of the compiled records, not an estimate of site age or preservation: lithic records are mostly short Holocene/Pleistocene intervals, whereas fossil records include older localities.

![Homo age structure](images/fig-age-structure.png)

*Figure 3. Homo midpoint ages on a log scale (A) and median/IQR under three age definitions (B). The midpoint is the primary descriptive age; endpoints show how the summary depends on the interval.*

## 5. Age-density description

On the 448 Homo midpoint ages (support 0.00725–3.03 Ma), three continuous densities are fitted by maximum likelihood on ln(age), truncated to the observed support: a one-parameter truncated power law, a log-normal and a log-logistic distribution.

| model | k_params | log_likelihood | aic | delta_aic | akaike_weight |
| --- | --- | --- | --- | --- | --- |
| Truncated power law | 1 | -804.1 | 1610 | 55.51 | 7.094e-13 |
| Log-normal | 2 | -776.7 | 1557 | 2.817 | 0.1965 |
| Log-logistic | 2 | -775.3 | 1555 | 0 | 0.8035 |

The log-logistic model has the largest Akaike weight (0.804); the log-normal has 0.196 and the truncated power law has 0.000 (ΔAIC 55.5). The truncated power-law exponent is α = 1.043 (β = −α = -1.043); the midpoint-bootstrap 95% CI for α is 0.999–1.088 (5000 resamples, fixed support).

This is a description of the age distribution of compiled records. Discovery, dating effort, publication and land history are not separately observed here, so the curve is not an estimate of preservation probability or population size. The AIC comparison is a descriptive relative fit on the observed support; records are not independent draws and the assemblage is not a probability sample.

![Age-density models](images/fig-age-density-models.png)

*Figure 4. Midpoint age-density fits (A) and CDFs (B); models are truncated to the observed midpoint support.*

## 6. The Levant subset

Within 28–38° N and 34–42° E there are **17** Homo-containing records: **Other / indeterminate Homo**: 6, **H. sapiens only**: 6, **H. neanderthalensis only**: 3, **Both H. sapiens and H. neanderthalensis**: 2.

For the descriptively comparable subsets (H. sapiens only vs H. neanderthalensis only), the species-group median midpoints are compared with a label-permutation rank test: P = **1.000** (n = 6 vs 3), median difference 14.2 ka, bootstrap 95% CI -37.6 to 85.5 ka. The sapiens-only midpoints fall on both sides of the Neanderthal-only midpoint range: 3 above and 3 below. The intervals, the mixed-taxon records and the other 6 records are shown explicitly in Figure 5.

![Levant intervals](images/fig-levant-intervals.png)

*Figure 5. Homo-containing localities in the Levant, with reported age intervals and taxonomic group.*

## 7. Morphology compilation: coverage and trait inventory

Of **1008** morphology records, **840** contain a numeric value and **168** are explicit no-data records. 26 of 28 species have at least one reported record; the two without one are Australopithecus bahrelghazali, Australopithecus deyiremeda. Records derive from 118 distinct source strings; 367 records (36.4%) are explicitly labelled species means.

![Morphology coverage](images/fig-morphology-coverage.png)

*Figure 6. Reported records by species and feature system. Cell labels are record counts; blank = no reported record. These counts are records, not independent specimens.*

| system | domain | records | reported | no data | species (reported) | traits | max species / trait | traits compared |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Endocranial volume | Cranial | 75 | 69 | 6 | 22 | 1 | 21 | 1 |
| Craniofacial | Cranial | 156 | 156 | 0 | 11 | 15 | 11 | 15 |
| Supraorbital torus | Cranial | 34 | 13 | 21 | 7 | 1 | 7 | 0 |
| Postcanine teeth | Dental | 163 | 141 | 22 | 17 | 20 | 10 | 20 |
| Anterior teeth | Dental | 58 | 58 | 0 | 11 | 12 | 10 | 12 |
| Enamel thickness | Dental | 56 | 35 | 21 | 8 | 8 | 6 | 0 |
| Mandible | Mandible | 74 | 57 | 17 | 16 | 10 | 15 | 7 |
| Pelvis | Pelvis | 125 | 125 | 0 | 10 | 8 | 9 | 8 |
| Bony labyrinth | Basicranium / ear | 35 | 6 | 29 | 6 | 2 | 6 | 0 |
| Cochlear biometry | Basicranium / ear | 78 | 78 | 0 | 2 | 7 | 2 | 0 |
| Foramen magnum | Cranial | 30 | 5 | 25 | 3 | 3 | 2 | 0 |
| Postcranial | Postcranial | 55 | 55 | 0 | 3 | 24 | 2 | 0 |
| Molar cusp areas | Dental | 40 | 40 | 0 | 1 | 5 | 1 | 0 |
| Cranial base flexion | Cranial | 28 | 1 | 27 | 1 | 1 | 1 | 0 |
| Limb proportions | Postcranial | 1 | 1 | 0 | 1 | 2 | 1 | 0 |

Coverage is uneven both across systems and across species. The sparsest systems in reported records are `flexion` (1), `limbs` (1), `foramen` (5), `labyrinth` (6), `torus` (13). The largest reported counts are 156 craniofacial records and 141 postcanine records.

Trait extraction turns 793 reported records into **1,032 numeric trait values** and **119 named traits**. 67 traits cover at least six species and 45 cover at least ten. **63** traits satisfy the descriptive contrast rule (≥6 species; at least two clades with ≥2 species each). 23 species have at least one parsed trait value; 793 records contribute at least one value. The remaining reported records are compound dental statements with no unique named component or the one ECV lower bound.

![Trait coverage](images/fig-morphology-trait-coverage.png)

*Figure 7. (A) The traits with the widest species coverage. (B) Species with at least one reported record in each feature system, annotated with the number of named traits in that system.*

## 8. Morphology across clades: more than endocranial volume

The trait table is not limited to ECV. It covers craniofacial dimensions, dental dimensions, enamel thickness, mandibular robusticity, pelvic measurements, labyrinthine canals and postcranial cross-sections. The descriptive across-clade scan uses the species-level medians of all traits that meet the coverage rule. For each trait the omnibus Kruskal–Wallis statistic uses only the clades with at least two species for that trait; P values are label permutations and q values are Benjamini–Hochberg adjusted across the 63 trait contrasts.

| trait | system | unit | species | ε² | P (perm) | BH q | Early | Australopithecus | Paranthropus | Homo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bi-parietal breadth | Craniofacial | mm | 10 | 0.70 | 0.008 | 0.17 | — | 99 | 96 | 118 |
| ASIS–AIIS angle | Pelvis | ° | 7 | 0.70 | 0.058 | 0.22 | 37.5 | 33.55 | 25.9 | 21.4 |
| Endocranial volume | Endocranial volume | cc | 21 | 0.69 | 0.0002 | 0.01 | 341.2 | 420 | 484.6 | 826 |
| Mandibular I2 LL | Anterior teeth | mm | 8 | 0.67 | 0.035 | 0.19 | — | 8 | — | 7.3 |
| Posterior cranial length | Craniofacial | mm | 10 | 0.61 | 0.019 | 0.17 | — | 52 | 54 | 70 |
| Ischium length (ISL) | Pelvis | mm | 6 | 0.61 | 0.135 | 0.27 | — | 50.85 | 65.8 | 60.5 |
| Tuberoacetabular sulcus width (TAS) | Pelvis | mm | 6 | 0.61 | 0.132 | 0.27 | — | 16.88 | 17.8 | 10.1 |
| Mental foramen height index | Mandible | index | 11 | 0.57 | 0.017 | 0.17 | — | 53 | 51 | 48 |
| Post-orbital constriction index | Craniofacial | index | 10 | 0.56 | 0.024 | 0.17 | — | 75 | 62 | 79 |
| Corpus area at M1 | Mandible | mm² | 11 | 0.54 | 0.023 | 0.17 | — | 539 | 742 | 425 |
| Symphysis area at M1 | Mandible | mm² | 11 | 0.54 | 0.026 | 0.17 | — | 606 | 835 | 467 |
| Symphysis width | Mandible | mm | 11 | 0.52 | 0.023 | 0.17 | — | 20 | 26 | 18 |
| Corpus thickness at M1 | Mandible | mm | 15 | 0.50 | 0.005 | 0.16 | — | 20 | 26 | 16.6 |
| Maxilloalveolar length | Craniofacial | mm | 11 | 0.48 | 0.040 | 0.19 | — | 67 | 78 | 65 |
| Supraorbital height index | Craniofacial | index | 11 | 0.48 | 0.042 | 0.19 | — | 56 | 50 | 59 |

The clade scan places **13 traits at ε² ≥ 0.50** and **1 trait at BH q < 0.05** (endocranial volume; q = 0.013). The largest descriptive effect sizes span several anatomical systems: bi-parietal breadth, the ASIS–AIIS pelvic angle, endocranial volume, mandibular I2 labiolingual length, posterior cranial length, the mental foramen height index, the post-orbital constriction index and mandibular corpus size. These contrasts span 6–15 species each (ECV: 21 species), so most unadjusted P values do not remain small after the 63-trait q adjustment. The pattern is a description of these species values, not a test of adaptive cause or phylogenetic independence.

Examples by anatomical domain:

- **Cranial capacity.** Species-level median ECV is 341 cc in Early hominins (n=2), 420 cc in Australopithecus (n=5), 485 cc in Paranthropus (n=3) and 826 cc in Homo (n=11); ε² = 0.69, permutation P = 0.0002, q = 0.01.
- **Craniofacial form.** Bi-parietal breadth is wider in Homo (median 118 mm) than in Australopithecus (99 mm) and Paranthropus (96 mm); ε² = 0.70. The post-orbital constriction index is 79 in Homo vs 62 in Paranthropus; palate breadth is 40 mm in Homo, 30 mm in Australopithecus and 35 mm in Paranthropus.
- **Dentition.** Mandibular M1 mesiodistal length is similar in the 10 species with values (Homo median 12.45 mm vs Australopithecus 13.10 mm; ε² = 0.05, P = 0.277). Twenty postcanine MD/BL traits, 12 anterior tooth traits and eight enamel traits are available in the trait table. The anterior tooth traits are included in the scan; enamel metrics have at most six species per trait and do not meet the contrast rule.
- **Mandible.** Corpus thickness at M1 is largest in Paranthropus (median 26.0 mm), intermediate in Australopithecus (20.0 mm) and smallest in Homo (16.6 mm); ε² = 0.50, P = 0.005, q = 0.16. Corpus area, symphysis area, symphysis width and the mental foramen height index show parallel descriptive separation.
- **Pelvis.** The ASIS–AIIS angle differs descriptively between Homo (median 21.4°) and Australopithecus (33.5°); ε² = 0.70, P = 0.058, q = 0.22. Seven other pelvic traits (ilium orientation, sciatic notch, ischium/lower ilium/acetabulum length, tuberoacetabular sulcus and iliac tubercle width) are tabulated; their species coverage is 6–10 and several include a singleton Paranthropus species.
- **Basicranium, ear and postcranium.** Labyrinthine canal radii cover 6 species, cochlear traits 2 species, foramen-magnum traits 2–3 and postcranial cross-sections 2–3; these support descriptive values only and were not entered into clade contrasts. Their trait-level values are retained in the trait table.

![Clade profiles](images/fig-morphology-clade-profiles.png)

*Figure 8. Species-level trait medians for ten representative traits across anatomical domains. Points are species; boxes and black bars are descriptive. ε², permutation P and BH q are shown where the trait met the coverage rule; otherwise the panel is marked descriptive only.*

## 9. Species morphological profiles

Figure 9 shows the species-by-trait matrix for 12 broadly covered traits. Values are column-standardised species medians, so colours compare species within a trait and do not represent an overall size or phylogenetic score. Grey cells indicate that no numeric trait value is available. The figure makes the distribution of missing data visible alongside the morphology: coverage is dense for cranial, postcanine and mandibular traits and sparse for enamel, labyrinthine and postcranial traits.

![Species profiles](images/fig-morphology-species-profiles.png)

*Figure 9. Column-standardised species medians for 12 traits spanning the morphology table. Grey = no numeric value.*

## 10. Scope and limitations

1. The site and morphology tables are curated compilations, not probability samples. Records are not independent draws and species are not independent evolutionary replicates; all P values describe the assembled values under label permutation.
2. Site ages are reported intervals from heterogeneous dating methods and resolutions. The midpoint is a convenient descriptive summary; endpoints and interval width carry uncertainty. The age-density comparison describes the compiled record and cannot separate preservation, sampling, dating and research intensity.
3. The morphology table has uneven coverage. 168 records are explicit no-data, 367 records are species means, and several systems have only 1–6 numeric records. Record counts are not specimen counts.
4. Trait parsing is deliberately conservative. Compound dental statements that do not label a single component (for example a text string listing several teeth) remain at record level and do not enter trait-level summaries. Ranges are reduced to midpoints, ± values to their centre.
5. The clade contrasts are descriptive, unweighted species comparisons without phylogenetic or body-size control. They do not estimate causal effects; BH q values account only for the number of traits examined, not for dependence among traits or species.

## 11. Reproducibility and files

```bash
pip install -r requirements.txt
cd reproduction_package
python code/analyze.py
python code/analyze.py --sync-github   # refresh README images and github_readme/ANALYSIS.md
python code/test_analysis.py
```

Input SHA-256: sites `fb0ed6186773d4029c4421f10b21a2de5f18dc31e63e837da12f23c8a2c37bbe`; morphology `d26642759e0d4dac06bff135421675d5fb0fe87731c75496bbd6f44d9e11c0d8`. Tested with Python 3.12.4, NumPy 1.26.4, pandas 2.2.2, SciPy 1.13.1, Matplotlib 3.8.4.

| Output | Contents |
|---|---|
| `results/descriptive_report.md` | this document |
| `results/analysis_report.txt` | compact Chinese plain-text summary |
| `results/descriptive_results.json` | machine-readable counts, tests, model fits and metadata |
| `results/tables/morphology_coverage.csv` | reported/no-data records by species × feature system |
| `results/tables/morphology_system_summary.csv` | one row per feature system |
| `results/tables/morphology_trait_inventory.csv` | all 119 named traits, units and coverage |
| `results/tables/morphology_trait_species.csv` | species-level trait medians |
| `results/tables/morphology_trait_tests.csv` | the 63 clade contrasts with ε², permutation P and BH q |
| `results/tables/site_age_summary.csv` | Homo age summaries for three age definitions |
| `results/tables/site_age_subsets.csv` | midpoint age by record subset |
| `results/tables/site_age_by_source.csv` | midpoint age by source |
| `results/tables/site_latitude_bands.csv` | counts by 10° latitude band |
| `results/tables/site_taxon_counts.csv` | non-exclusive named-taxon mention counts |
| `results/tables/age_density_models.csv` | truncated power-law, log-normal and log-logistic fits |
| `results/tables/levant_sites.csv` | the 17 Levant records with group labels and intervals |

Figures are in `results/figures/` (files numbered in the order shown above).

## 12. Sources behind the data and models

- Measurement sources are cited row-by-row in `morphology/hominin_morphology_en.csv`; provenance and verification notes are in `morphology/verification_report.md`. Key morphology sources include Berger et al. 2015 (*eLife* 4:e09560), Olejniczak et al. 2008 (*Biol. Lett.* 4:406–410) and the sources in `morphology/expansion_2026_sources.md`.
- Site provenance and quality-control records are in `site_audit/site_audit_report_after_fix.md` and `site_audit/revision_log.md`.
- Age-density context: Surovell et al. 2009, *J. Archaeol. Sci.* 36:1715–1724; Surovell & Brantingham 2007, *J. Archaeol. Sci.* 34:1868–1877.
- Site data: F. Clark Howell Human Origins Locality Data Collective; Paleobiology Database (Uhen MD, et al. Paleobiology Database User Guide, *PaleoBios* 2023;40(11); 2026;43(1)).

