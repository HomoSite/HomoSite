<div align="center">

# 🌍 HomoSite

**An interactive map of hominin fossil and lithic localities, with a linked morphology compilation**

[🌐 Live Demo](https://homosite.github.io/HomoSite/) &nbsp;·&nbsp; [📄 MIT License](LICENSE)

</div>

---

<p align="center">
  <img src="images/hero-map.jpg" alt="HomoSite interactive map" width="860"/>
</p>
<p align="center"><sub>Current 1,744-site build. The Esri basemap tiles load from the network in a regular browser.</sub></p>

## About

HomoSite is an interactive web map of **1,744 hominin fossil and lithic localities** worldwide.
Every site is clickable, showing its reported age, taxonomic attribution, depositional context,
fossil/lithic assemblage and references, with filtering by taxon, age, molecular evidence,
site type and keyword.

The companion **species morphology compilation** contains **28 hominin species, 1,008 records
across 15 feature systems** (840 records with a reported numeric value, 168 explicit no-data
records). It includes endocranial volume, craniofacial dimensions, dentition, enamel thickness,
mandibular robusticity, the bony labyrinth and cochlear biometry, pelvic morphology and
postcranial cross-sections.

A current **descriptive analysis** of the site table and morphology table is in
[`ANALYSIS.md`](ANALYSIS.md). It describes coverage, age intervals, taxonomy and species-level
morphological variation using the data now in the repository.

## 📊 Key figures

| Metric | Value |
|---|---:|
| Localities | **1,744** |
| Reported site age bounds | 0.002–7.2 Ma (all records); 0.002–3.67 Ma (Homo-containing) |
| Sources | F. Clark Howell Data Collective 1,418 · Paleobiology Database 157 · curated 169 |
| Site types | lithic 1,241 · fossil 503 |
| Records without references | 56 |
| Molecular evidence | 77 (59 aDNA · 15 proteome · 3 both) |
| Homo-containing locality records | 448 |
| Morphology species / records / feature systems | 28 / 1,008 / 15 |
| Morphology reported / no-data records | 840 / 168 |
| Named numeric traits parsed | **119** (1,032 trait values from 793 records) |
| Traits with descriptive clade contrasts | **63** |

## 🔎 What the current data show

- **Site ages are intervals.** For the 448 *Homo*-containing records the reported bounds are
  0.002–3.67 Ma and the **interval-midpoint median is 90.5 ka** (IQR 41.1–354.8 ka).
  The median interval width is 25.0 ka and 60 intervals are point ages. The youngest-bound
  median is 62.5 ka and the oldest-bound median is 109.5 ka.
- **The compiled age distribution is described by a flexible decay.** On the 448 Homo midpoint
  ages (0.00725–3.03 Ma), a truncated log-logistic density has the largest Akaike weight
  (0.803); the log-normal has 0.197 and a truncated power law 0.000 (ΔAIC = 55.5, α = 1.043).
  This is a description of the compiled age distribution, not an estimate of preservation or
  population size.
- **Morphology coverage is uneven.** 26 of 28 species have at least one reported record
  (the exceptions are *Australopithecus bahrelghazali* and *A. deyiremeda*). 367 records
  (36.4%) are explicitly species means, so record counts are not independent specimen counts.
  The sparsest systems are flexion (1 reported record), limbs (1), foramen (5), labyrinth (6)
  and torus (13).
- **Morphology is analysed across all 15 feature systems, not only brain size.** 1,032 numeric
  trait values → 119 named traits → **63 descriptive clade contrasts**. The traits span
  craniofacial dimensions, anterior and postcanine dentition, enamel thickness, mandibular
  robusticity, pelvic morphology, the labyrinth and the cochlea.
- **The broadest descriptive contrasts are not confined to endocranial volume.** The largest
  effect sizes (ε²) are bi-parietal breadth (0.70), the ASIS–AIIS pelvic angle (0.70),
  endocranial volume (0.69), mandibular I2 labiolingual length (0.67), posterior cranial
  length (0.61), the mental foramen height index (0.57) and the post-orbital constriction
  index (0.56). Only endocranial volume reaches BH q < 0.05 (q = 0.013) in the 63-trait scan.
- **Endocranial volume by clade.** Species-level median ECV is 341 cc in Early hominins (2
  species), 420 cc in *Australopithecus* (5), 485 cc in *Paranthropus* (3) and 826 cc in
  *Homo* (11); Kruskal–Wallis H = 14.65, permutation P = 0.0002, ε² = 0.69.
- **Dental, mandibular and pelvic trait patterns.** Mandibular M1 mesiodistal length does not
  separate *Homo* and *Australopithecus* in the 10 species with values (ε² = 0.05, P = 0.277).
  Mandibular corpus thickness at M1 is largest in *Paranthropus* (median 26.0 mm), intermediate
  in *Australopithecus* (20.0 mm) and smallest in *Homo* (16.6 mm; ε² = 0.50, P = 0.005).
- **The Levant is a descriptive subset, not a population-replacement test.** Within
  28–38° N and 34–42° E there are 17 Homo-containing records: 6 *H. sapiens* only,
  3 *H. neanderthalensis* only, 2 both and 6 other/indeterminate *Homo*. The sapiens-only
  midpoints fall on both sides of the Neanderthal-only range (3 above, 3 below; P = 1.000).
- **Taxonomy is a compilation of mentions.** Among the 448 Homo-containing records, 403 match
  a named-species pattern, 42 mention more than one named species and 45 are unresolved.
  The 449 named mentions are non-exclusive: 193 *H. sapiens*, 114 *H. neanderthalensis*,
  56 *H. erectus* s.l. and 37 *H. heidelbergensis*.

The [full report](ANALYSIS.md) gives the methods, coverage tables, all trait
contrasts, limitations and file links. Machine-readable results are in
[`reproduction_package/results/descriptive_results.json`](reproduction_package/results/descriptive_results.json).

## 🗂️ Data & methods

### Data collection

The site table contains **1,744** records: **1,418** from the F. Clark Howell Human Origins
Locality Data Collective ([fossilized.org](https://fossilized.org/)), **157** from the
Paleobiology Database ([paleobiodb.org](https://paleobiodb.org/)) and **169** curated from
the literature. Fields include coordinates, minimum–maximum reported age, taxonomy, site
type, geological context, fossil/lithic description and references. Site type is lithic for
1,241 records and fossil for 503. Molecular evidence is recorded for 77 records.

The morphology table has species- and specimen-level records rather than independent
observations: each record is one published statement, which may be a specimen measurement,
a range, a small series or a species mean. See the
[morphology data dictionary](morphology/README.md) and
[verification report](morphology/verification_report.md).

### Site-table quality control

The table was checked against its sources and a record-level audit is kept in
[`site_audit/`](site_audit/). The final table has **56 records without references**,
**296 coordinate mismatches** to the source root page and **504 age ranges outside the
source union**; these flags are documented rather than silently overwritten. The audit
also records six exact-name duplicate pairs, 24 PBDB taxon mismatches and 28 PBDB ages
outside epoch bounds. See the
[post-audit report](site_audit/site_audit_report_after_fix.md) and
[revision log](site_audit/revision_log.md).

### Map construction

The interactive map is generated with [Folium](https://python-visualization.github.io/folium/)
and [Leaflet](https://leafletjs.com), with a satellite basemap. Points are coloured by a
rank-based age scale and molecular-evidence localities are outlined. The **Species morphology**
button opens an in-page dialog built from the shared morphology data; its payload is embedded
in the HTML. **Export Excel** includes the morphology sheets.

### Descriptive analysis

The analysis in the [reproduction package](reproduction_package/README.md) describes the
current site table and morphology table. Code is in
`reproduction_package/code/analyze.py` and `morphology_analysis.py`, with tests in
`reproduction_package/code/test_analysis.py`. Choices made explicit:

1. **Coverage comes before comparisons.** Counts and missingness are reported for every
   system before any species-level contrast; 1,008 records are never treated as 1,008
   independent specimens.
2. **Species are the morphology unit.** Records are parsed to a named trait value
   (range midpoint, ± centre, labelled components such as MD/BL and AET/RET). Species-level
   medians are compared descriptively across clades. A trait enters the scan when at least
   six species have a value and at least two clades contribute at least two species.
3. **Site ages are intervals.** The arithmetic midpoint is the primary descriptive age;
   youngest and oldest reported bounds are shown alongside it.
4. **Age-density description is a fit, not a demographic inference.** Three continuous
   distributions are fitted by maximum likelihood on ln(midpoint age), truncated to the
   observed midpoint support, and compared by AIC.
5. **Taxon labels are mentions, not independent counts.** A record naming two species
   contributes to both names.
6. **No causal or phylogenetic claim.** Species and site records are a curated set, not
   random samples; there is no tree or body-mass control. BH q values describe multiple
   trait comparisons and do not make the species independent.

### Software and reproducibility

Python 3.10+, NumPy, pandas, SciPy, Matplotlib and Folium. From `reproduction_package/`:

```bash
python -m pip install -r requirements.txt
python code/analyze.py          # regenerate results, figures and reports
python code/test_analysis.py    # parser, coverage, hashes, output consistency
python code/analyze.py --sync-github
```

The default run is deterministic (seed 20261222; 20,000 permutations; 5,000 bootstrap
resamples). Input SHA-256 hashes and tested library versions are stored in the JSON.

## 📈 Results

### Site inventory and taxonomy

The current build has 1,744 site records: 1,418 from the F. Clark Howell collective,
157 from PBDB and 169 curated from the literature. 1,241 are lithic and 503 are fossil;
77 carry molecular evidence (59 aDNA, 15 proteome, 3 both).

<p align="center">
  <img src="images/fig-site-inventory.png" alt="Site inventory" width="820"/>
</p>

The 448 Homo-containing records include 403 that match a named-species pattern, 42 that
mention more than one named species and 45 that do not match a named species. Named-taxon
mentions are non-exclusive: *H. sapiens* 193, *H. neanderthalensis* 114, *H. erectus* s.l.
56 and *H. heidelbergensis* 37.

<p align="center">
  <img src="images/fig-taxon-counts.png" alt="Named taxon mentions in Homo-containing locality records" width="760"/>
</p>

### Age structure and age-density description

The 448 Homo-containing age intervals span 0.002–3.67 Ma at their reported bounds.
Their midpoint median is **90.5 ka** (IQR 41.1–354.8 ka); the median width is 25.0 ka and
60 intervals are point ages. The youngest-bound median is 62.5 ka and the oldest-bound
median is 109.5 ka.

<p align="center">
  <img src="images/fig-age-structure.png" alt="Homo site age structure" width="800"/>
</p>

On the observed midpoint support (0.00725–3.03 Ma) the truncated log-logistic model has
Akaike weight 0.803 (log-normal 0.197; truncated power law 0.000, ΔAIC 55.5; power-law
α = 1.043, bootstrap 95% CI 0.999–1.088). The comparison describes the compiled midpoint
ages; it does not separate preservation, sampling, dating and research intensity.

<p align="center">
  <img src="images/fig-age-density-models.png" alt="Age-density model comparison" width="800"/>
</p>

### Morphology coverage: 15 systems, uneven documentation

840 of 1,008 morphology records are numeric and 168 are explicit no-data. 26 of 28 species
have at least one reported record; 367 records are explicitly species means. The reported
counts are largest for craniofacial (156) and postcanine (141) records and smallest for
flexion (1), limbs (1), foramen (5), labyrinth (6) and torus (13).

<p align="center">
  <img src="images/fig-morphology-coverage.png" alt="Morphology coverage by species and feature system" width="820"/>
</p>

Trait extraction yields **1,032 numeric trait values** from **793 records**, grouped into
**119 named traits**. 67 traits cover at least six species and 45 cover at least ten;
**63** meet the clade-contrast coverage rule. 23 species have at least one parsed trait value.

<p align="center">
  <img src="images/fig-morphology-trait-coverage.png" alt="Morphology trait coverage" width="820"/>
</p>

### Morphology across clades: cranial, dental, mandibular, pelvic and labyrinthine traits

The clade scan uses species-level trait medians and an omnibus Kruskal–Wallis statistic
restricted to clades with at least two species for that trait; P values are label
permutations and q values are Benjamini–Hochberg adjusted across the 63 traits. 13 traits
have ε² ≥ 0.50; only endocranial volume reaches BH q < 0.05 (q = 0.013).

- **Cranial capacity:** median species ECV 341 cc (Early hominins), 420 cc (*Australopithecus*),
  485 cc (*Paranthropus*), 826 cc (*Homo*); ε² = 0.69, P = 0.0002.
- **Craniofacial:** bi-parietal breadth median 118 mm in *Homo*, 99 mm in *Australopithecus*,
  96 mm in *Paranthropus* (ε² = 0.70). Post-orbital constriction index 79 in *Homo* vs 62
  in *Paranthropus*; palate breadth 40, 30 and 35 mm respectively.
- **Mandible:** corpus thickness at M1 has medians 26.0 mm (*Paranthropus*), 20.0 mm
  (*Australopithecus*) and 16.6 mm (*Homo*); ε² = 0.50, P = 0.005. Corpus area, symphysis
  area, symphysis width and the mental foramen height index show parallel patterns.
- **Dentition:** mandibular M1 mesiodistal length is similar in the 10 species with values
  (*Homo* median 12.45 mm vs *Australopithecus* 13.10 mm; ε² = 0.05, P = 0.277).
  Twenty postcanine MD/BL traits and 12 anterior tooth traits are in the scan; enamel traits
  have at most six species each and are reported descriptively.
- **Pelvis:** the ASIS–AIIS angle is 21.4° in *Homo* and 33.5° in *Australopithecus*
  (ε² = 0.70, P = 0.058). Seven other pelvic traits are tabulated.
- **Basicranium, ear and postcranium:** labyrinthine canal radii cover 6 species, cochlear
  traits 2 species, foramen-magnum traits 2–3 and postcranial cross-sections 2–3; these
  support descriptive values only.

<p align="center">
  <img src="images/fig-morphology-clade-profiles.png" alt="Morphology clade profiles across anatomical domains" width="860"/>
</p>

<p align="center">
  <img src="images/fig-morphology-species-profiles.png" alt="Standardised species morphological profiles" width="800"/>
</p>

<p align="center"><sub>Species morphological profiles for 12 broadly covered traits; cells are
column-standardised species medians and grey means no numeric value.</sub></p>

### The Levant subset

Within 28–38° N, 34–42° E there are 17 Homo-containing records: 6 *H. sapiens* only,
3 *H. neanderthalensis* only, 2 both and 6 other/indeterminate *Homo*. The sapiens-only
midpoints fall on both sides of the Neanderthal-only midpoint range (3 above, 3 below);
the descriptive rank comparison gives P = 1.000 (n = 6 vs 3), median difference 14.2 ka.
The intervals and mixed-taxon records are shown explicitly.

<p align="center">
  <img src="images/fig-levant-intervals.png" alt="Levantine Homo age intervals" width="800"/>
</p>

## 💬 Discussion

- **Sampling is not demography.** Young localities dominate the compiled record, age
  intervals are wide, and the age distribution has a clear young-mode shape. The age-density
  model describes these records; it does not estimate a taphonomic or population signal.
- **Morphology coverage is structured, not random.** *Homo* and *Paranthropus robustus*
  contribute many records, while several species and systems have one or zero numeric
  values. Record counts must not be treated as independent specimens.
- **Morphology is more than one number.** ECV has the best species coverage (21 species),
  but craniofacial, mandibular, pelvic and dental traits also separate or fail to separate
  clades in informative ways. Coverage limits what can be compared: 63 traits meet the
  coverage rule and many others are retained only as descriptive values.
- **Clade contrasts are descriptive.** They are unweighted species comparisons without a
  phylogenetic or body-mass control and are not causal estimates.
- **Levant intervals need independent population-level evidence.** Site intervals and taxon
  labels alone cannot establish replacement timing, gene flow or niche partitioning.

## 📚 Data sources & licenses

| Source | Records | License |
|---|---:|---|
| F. Clark Howell Human Origins Locality Data Collective ([fossilized.org](https://fossilized.org/), compiled by W. H. Gilbert) | 1,418 | CC BY-SA 4.0 |
| The Paleobiology Database ([paleobiodb.org](https://paleobiodb.org/)) | 157 | CC BY 4.0 |
| Curated from the primary literature | 169 | cite original sources |

Please attribute the original sources when reusing the site data. Morphology values are
literature measurements; cite the source in each row of the
[long table](morphology/hominin_morphology_en.csv) and read the
[verification report](morphology/verification_report.md) before reuse.

## 🔗 References

1. Uhen MD, et al. Paleobiology Database User Guide Version 1.0. *PaleoBios*. 2023;40(11).
2. Uhen MD, et al. Paleobiology Database User Guide Version 2.0. *PaleoBios*. 2026;43(1).
3. Gilbert WH, Carlson JP. Data models and global data integration in paleoanthropology.
4. Wood B, Boyle EK. Hominin taxic diversity: fact or fantasy? *Am J Phys Anthropol*. 2016;159(S61):37–78.
5. Surovell TA, et al. Correcting temporal frequency distributions for taphonomic bias. *J Archaeol Sci*. 2009;36:1715–1724.
6. Surovell TA, Brantingham PJ. A note on the use of temporal frequency distributions in studies of prehistoric demography. *J Archaeol Sci*. 2007;34:1868–1877.
7. Zaidner Y, et al. Evidence from Tinshemet Cave in Israel suggests behavioural uniformity across Homo groups. *Nat Hum Behav*. 2025;9:886–901.
8. Berger LR, et al. *Homo naledi*, a new species of the genus *Homo* from the Dinaledi Chamber, South Africa. *eLife*. 2015;4:e09560.
9. Olejniczak AJ, et al. Three-dimensional molar enamel distribution and thickness in *Australopithecus* and *Paranthropus*. *Biol Lett*. 2008;4:406–410.

## 📄 License

This project is licensed under the [MIT License](LICENSE). The underlying data are governed by the licenses of their original sources (see [Data sources & licenses](#-data-sources--licenses) above).
