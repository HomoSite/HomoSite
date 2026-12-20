<div align="center">

# 🌍 HomoSite

**An interactive online map of hominin fossil and lithic localities**

[🌐 Live Demo](https://homosite.github.io/HomoSite/) &nbsp;·&nbsp; [📄 MIT License](LICENSE)

</div>

---

<p align="center">
  <img src="images/hero-map.jpg" alt="HomoSite interactive map" width="860"/>
</p>

## About

HomoSite is a user-friendly interactive web map of **1,746 hominin fossil and lithic sites** worldwide, presenting a visualization of hominin evolution. Every site is clickable, showing its age, taxonomic attribution, depositional context, fossil/lithic assemblage, and references, with one-click filtering by taxon, age, molecular evidence, site type, and keyword search.

Several preliminary analyses utilizing its data confirm the **taphonomic bias** in human evolution, and a **population transition in the Levant** can also be observed.

## 📊 Key figures

| Metric | Value |
|---|---|
| Localities | **1,746** |
| Age range | 7 Ma – 19 ka |
| Sources | F. Clark Howell Data Collective 1,420 · Paleobiology Database 157 · literature 169 |
| Site types | lithic 1,241 · fossil 503 |
| *Homo* localities | 448 |
| Molecular evidence | 77 (59 aDNA · 15 proteome · 3 both) |

## 🗂️ Data & methods

### Data collection

A global database of 1,746 hominin-bearing and archaeological localities (7 Ma – 19 ka) was assembled from three sources: the **F. Clark Howell Human Origins Locality Data Collective** ([fossilized.org](https://fossilized.org/); *n* = 1,420), the **Paleobiology Database** ([paleobiodb.org](https://paleobiodb.org/); *n* = 157), and records obtained from the literature (*n* = 169). For each locality, geographic coordinates, a minimum–maximum age range, taxonomic attribution, site type, geological context, and the associated fossil or lithic assemblage were collected. Molecular evidence (ancient DNA or proteomes) was recorded for 77 localities.

### Quality control

Taxonomic attributions were normalized to genus and species level and reconciled against the cited primary sources. Each age assignment was checked against its original publication, and localities with unreliable or erroneous dating were removed or corrected. Bibliographic fields were audited to remove editorial annotations and miscited references. Because the F. Clark Howell Data Collective flags AI-assisted entries, all records were checked against their cited primary literature and corrected where necessary.

### Map construction

The interactive map was generated with [Folium](https://python-visualization.github.io/folium/) using the [Leaflet](https://leafletjs.com) JavaScript library, with an Esri World Imagery basemap. Points are colored by age (quantile-mapped), and localities with molecular evidence are outlined to distinguish them visually.

### Statistical analysis

Analyses were restricted to the genus *Homo* (*n* = 448). Taxa were grouped into eight categories plus an "indeterminate" category. Temporal ranges of lithic industries were summarized by their 5%–95% quantiles, and the taphonomic power-law exponent β was estimated by ordinary least-squares regression on logarithmically binned site densities.

## 📈 Results

### Taxonomic composition of Homo

Of 1,746 localities, **448** are attributable to the genus *Homo* (3.67–0.013 Ma). *H. sapiens* is the most abundant taxon (*n* = 193), followed by *H. neanderthalensis* (114), *H. erectus* (56), *H. heidelbergensis* (39), *Homo* sp. indeterminate (37), early *Homo* (23), *H. longi*/Denisovan (22), *H. floresiensis*/luzonensis (4), and *H. naledi* (1).

<p align="center">
  <img src="images/fig2-taxonomy.png" alt="Taxonomic composition" width="720"/>
</p>
<details>
<summary><b>Younger than 0.8 Ma subset</b></summary>
<p align="center"><img src="images/fig2-taxonomy-young.png" width="720"/></p>
</details>

### Temporal distribution & taphonomic bias

Site ages are strongly skewed toward the recent: the median age is **109.5 ka**, 44.9% of localities are younger than 100 ka, 77.0% are younger than 0.5 Ma, and only 14.7% exceed 1 Ma. Site frequency density decays as a power law with age (β = −1.09, R² = 0.872, *p* < 0.001), indicating that preservation and discovery probability decline steeply and monotonically with site age.

<p align="center">
  <img src="images/fig3-powerlaw.png" alt="Taphonomic bias power law" width="720"/>
</p>

### Levantine H. sapiens–H. neanderthalensis succession

Within the Levant (28–38° N, 34–42° E), **17** *Homo* localities resolve a three-phase succession: early *H. sapiens* (Misliya 177–185 ka, Skhul 90–130 ka, Qafzeh 90–120 ka) → Neanderthal occupation (Dederiyeh 50–70 ka, Amud 50–70 ka, Kebara 48–64 ka) → Late Pleistocene *H. sapiens* return (Geula 42–45 ka, Ksar Akil 21–43 ka, Raqefet 11.7–13.7 ka). Two localities (Tinshemet, Üçağızlı) yield both taxa, consistent with population interaction at the *sapiens*–Neanderthal interface.

<p align="center">
  <img src="images/fig4-levant.png" alt="Levantine succession" width="720"/>
</p>

### Lithic industry chronology

Temporal ranges (5%–95% quantiles) are consistent with the expected technological succession: Oldowan 2.64–1.00 Ma; Acheulean 1.23–0.14 Ma (earliest at Kokiselei 4, 1.76 Ma); Middle Stone Age 0.24–0.03 Ma; Mousterian 0.23–0.03 Ma; with Levallois (0.27–0.06 Ma) and Aterian (0.13–0.05 Ma) as regional variants.

<p align="center">
  <img src="images/fig5-industries.png" alt="Lithic industry spatiotemporal distribution" width="720"/>
</p>
<details>
<summary><b>Younger than 0.8 Ma subset</b></summary>
<p align="center"><img src="images/fig5-industries-young.png" width="720"/></p>
</details>
<p align="center">
  <img src="images/fig6-ranges.png" alt="Lithic industry temporal ranges" width="720"/>
</p>
<details>
<summary><b>Younger than 0.8 Ma subset</b></summary>
<p align="center"><img src="images/fig6-ranges-young.png" width="720"/></p>
</details>

### Depositional context

Among the 448 *Homo* localities, 140 are cave sites, 40 are rock shelters, and 32 are open-air contexts (236 could not be automatically assigned). Cave localities dominate the *Homo* record throughout the Pleistocene, with open-air sites contributing proportionally more to the earliest (≥1 Ma) record.

<p align="center">
  <img src="images/fig7-context.png" alt="Depositional context" width="720"/>
</p>
<details>
<summary><b>Younger than 0.8 Ma subset</b></summary>
<p align="center"><img src="images/fig7-context-young.png" width="720"/></p>
</details>

## 💬 Discussion

The *Homo* record assembled here is profoundly incomplete and biased by taphonomic loss, preservation, and research history. Key cautions and insights:

- **Temporal skew** — raw site-frequency curves cannot be read directly as demographic signals; correcting for time-dependent taphonomic bias is essential.
- **Modern-human bias** — *H. sapiens* and Neanderthals dominate simply because younger, better-preserved, and more intensively studied sites survive preferentially.
- **Levantine succession** — alternating and partly overlapping occupations argue against simple linear replacement, favoring ecological niche partitioning.
- **Data quality** — 37.1% of records (647/1,746) still lack available references, and 35 fossil-labelled localities lack fossil descriptions; further curation is ongoing.

## 📚 Data sources & licenses

| Source | Records | License |
|---|---|---|
| F. Clark Howell Human Origins Locality Data Collective ([fossilized.org](https://fossilized.org/), compiled by W. H. Gilbert) | 1,420 | CC BY-SA 4.0 |
| The Paleobiology Database ([paleobiodb.org](https://paleobiodb.org/)) | 157 | CC BY 4.0 |
| Curated from the primary literature | 169 | cite original sources |

Please attribute the original sources when reusing this dataset.

## 🔗 References

1. Uhen MD, et al. Paleobiology Database User Guide Version 1.0. *PaleoBios*. 2023;40(11).
2. Uhen MD, et al. Paleobiology Database User Guide Version 2.0. *PaleoBios*. 2026;43(1).
3. Gilbert WH, Carlson JP. Data models and global data integration in paleoanthropology.
4. Wood B, Boyle EK. Hominin taxic diversity: fact or fantasy? *Am J Phys Anthropol*. 2016;159(S61):37–78.
5. Raup DM. Taxonomic diversity during the Phanerozoic. *Science*. 1972;177:1065–1071.
6. Surovell TA, et al. Correcting temporal frequency distributions for taphonomic bias. *J Archaeol Sci*. 2009;36:1715–1724.
7. Surovell TA, Brantingham PJ. A note on the use of temporal frequency distributions in studies of prehistoric demography. *J Archaeol Sci*. 2007;34:1868–1877.
8. Zaidner Y, et al. Evidence from Tinshemet Cave in Israel suggests behavioural uniformity across Homo groups. *Nat Hum Behav*. 2025;9:886–901.
9. Shea JJ. Neandertals, competition, and the origin of modern human behavior in the Levant. *Evol Anthropol*. 2003;12:173–187.
10. Hershkovitz I, et al. The earliest modern humans outside Africa. *Science*. 2018;359:456–459.
11. Harvati K, et al. Apidima Cave fossils provide earliest evidence of Homo sapiens in Eurasia. *Nature*. 2019;571:500–504.

## 📄 License

This project is licensed under the [MIT License](LICENSE). The underlying data are governed by the licenses of their original sources (see [Data sources & licenses](#-data-sources--licenses) above).
