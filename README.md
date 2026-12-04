# human-omics-libraries
Eight reference CSVs for untargeted human LC–MS annotation. Contains 11k+ library entries and 5k+ distinct compounds 


V37 contains **11,553 library entries** and **5,786 distinct compound IDs**.

## Libraries

| Specimen | Metabolomics | Lipidomics |
| --- | ---: | ---: |
| Clinical tissue | 856 | 3,371 |
| Serum and plasma | 856 | 3,339 |
| Saliva | 450 | 925 |
| Human cell lines | 369 | 1,387 |

Download the CSV for your specimen and assay from the repository’s **Releases** tab. Each file has 70 columns.

## Use in MetaScope

In Progenesis QI, select **MetaScope** under **Identify Compounds** and choose the CSV as the compound database. Set the neutral-mass tolerance for your acquisition. Review `Identity Level`, `Same Neutral Mass Candidates in CSV`, and `Phase Search Priority` before assigning a hit. Confirm ambiguous matches with fragmentation or suitable reference standards. [MetaScope documentation](https://www.nonlinear.com/progenesis/qi/v3.1/faq/compound-search-metascope.aspx)

V37 is a research candidate. CSV structure and Excel readback passed. Native Progenesis QI import remains untested.

## Documentation and reuse

[Methodology](docs/methodology.md) · [V37 release notes](releases/v37-rc1.md)

Source terms apply to reused material. HMDB and MiMeDB data carry noncommercial terms. Commercial use of HMDB material requires permission. Cite the dataset and the applicable upstream sources. [HMDB terms](https://www.hmdb.ca/downloads) · [MiMeDB terms](https://mimedb.org/compliance)
