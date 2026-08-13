# Public Chemical Manufacturing Datasets

By Scott Duncan. Reach me on LinkedIn here: https://www.linkedin.com/in/s-r-duncan/

A list of public datasets for testing AI specifically on chemical manufacturing problems. Companies closely guard their process data and drawings, so most people looking for something to test against come up empty. This repo provides easy access to public sets worth using.

Two sections: **P&IDs** contain actual piping & instrumentation diagrams from real permitted facilities. **Time series** are process datasets for fault detection, anomaly detection, and soft sensor work.

Inspired by [awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets).

---

## P&IDs

Every one of these is a water treatment facility, which is not a coincidence. If you discharge treated water to a river or the ground you need a permit, and the permit application goes into a public docket along with the supporting engineering drawings.


| Dataset | Facility | Page #'s containing P&IDs | Format | Size | Terms | Other info in document |
|---|---|---|---|---|---|---|
| [Haile Gold Mine CWTP](https://des.sc.gov/sites/des/files/media/document/BOW_HGM_ContactWWTreatmentUpgrade.pdf) | Gold mine contact water treatment in South Carolina | 47–60 | Digital PDF | 13 MB | SC public record, no stated license | Process flow diagram, permit application, design basis narrative |
| [Pahala WWTP](https://www.epa.gov/system/files/documents/2021-08/pahala-wwtp-design-build-drawings-2021-07-23.pdf) | Municipal wastewater treatment plant in Hawaii | 9–25 | Digital PDF | 7 MB | US federal government work | Legend, abbreviation and symbol sheets, process schematic, site and civil plans |
| [Virden WWTF](https://www.gov.mb.ca/sd/eal/registries/5697virden/2019-04-26_5697_00_phase_2_p_and_i_drwngs.pdf) | Municipal wastewater treatment plant in Manitoba, Canada | 5–14 | Scanned images | 3 MB | Manitoba public registry, no stated license | Drawing set only |
| [Salina WWTP BDR](https://www.salina-ks.gov/media/utilities/Document%20Library/Salina_WWTP_Improvement_Project_BDR_Report_Final_051121%20%281%29.pdf) | Municipal wastewater treatment plant in Kansas | 114, 117, 119, 121, 126, 127, 132, 134 | Digital PDF, mixed text layer | 33 MB | Municipal public record, no stated license | Full basis of design report, electrical diagrams, existing plant condition assessment, alternatives evaluation, cost estimates |
| [Ruttan Mine WTP](https://gov.mb.ca/sd/eal/registries/294.30/20250618_letter.pdf) | Mine water treatment in Manitoba, Canada | 50–52, 62–63 | Digital PDF | 18 MB | Manitoba public registry, no stated license | Plant operating manual, water quality monitoring data, regulatory correspondence |

> **On terms:** these documents are public records, which guarantees you can *access* them. It is not the same as a license to redistribute. The drawings themselves were prepared by engineering consultants who generally retain copyright, so treat these as free to download, read, and test against, and check before republishing the drawings themselves. The Pahala set is the cleanest of the group, being a US federal government work.




---

## Time-series

A collection of both real and simulated time-series datasets for a variety of chemical processes.

| Dataset | Source | Process | Size | Terms | Strengths | Link to Research Paper |
|---|---|---|---|---|---|---|
| [Tennessee Eastman Process](https://www.kaggle.com/datasets/afrniomelo/tep-csv) | Simulated data | Reactor, separator, stripper | 1.8 GB | Public domain dedication (stated in the Kaggle user agreement) | The standard fault detection benchmark, so results are comparable to everyone else's | [Downs & Vogel](https://users.abo.fi/khaggblo/RS/Downs.pdf) |
| [NOBOOM](https://www.kaggle.com/datasets/faebs94/noboom-anomaly-detection-in-chemical-processes) | Real data (lab, pilot, industrial) | Distillation, batch and continuous | 295 MB | CC BY 4.0 | Real labeled process data across three plant scales, including one BASF industrial process | [OpenReview](https://openreview.net/pdf?id=qiLboR0ocm) |
| [Coal-Fired Industrial Boiler](https://www.kaggle.com/datasets/nikitamanaenkov/time-series-of-industrial-boiler-operations) | Real data | Coal-fired boiler, chemical plant | 11 MB | CC BY 4.0 | Real plant data at 5 second resolution, small enough to prototype against quickly | [ResearchGate](https://www.researchgate.net/publication/391460709_A_long-tailed_distribution_time-series_dataset_in_boiler_equipment) |
| [IndPenSim](http://www.industrialpenicillinsimulation.com/) | Simulated data, validated against real plant | 100,000 L penicillin fermentation | 207 MB simulator, 480 MB for the [100-batch dataset](http://dx.doi.org/10.17632/pdnjz7zz5x.1) | CC BY 4.0 (100-batch dataset); simulator is a free download | Batch data with Raman spectroscopy, useful for soft sensors and bioprocess modeling | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0098135424004095) |

The three Kaggle sets need a free Kaggle account to download, but no license agreement beyond the terms listed above.

---

## Contributing

Know a public dataset that belongs here? [Open a dataset suggestion](https://github.com/ScottDuncanAI/public-chemical-manufacturing-datasets/issues/new?template=new-dataset.yml) — the form asks for the link, what the data is, and what condition it is in. The bar is that it has to be publicly downloadable without a license agreement or an NDA.

Found a dead link? These are mostly PDFs on government servers and they move. [Report it here](https://github.com/ScottDuncanAI/public-chemical-manufacturing-datasets/issues/new?template=broken-link.yml).

## License

The datasets linked here are owned by their respective sources and carry their own terms, listed per row in the tables above. This repo only collects the links and descriptions, which are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see [LICENSE](LICENSE).
