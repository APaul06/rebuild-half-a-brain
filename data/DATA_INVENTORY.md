# Data inventory — larval connectome GNN / ablation project

Workspace layout: `data/` = your upload + derived files, `ext/` = downloaded repos, `scripts/` = my code.

## Downloaded and verified

| Role in plan | Dataset | Path | Contents |
|---|---|---|---|
| Core graph | Winding et al. 2023 larval brain connectome (your upload) | `data/Supplementary-Data-S1/` | 2,952 neurons; aa/ad/da/dd + all-all matrices (note: matrices use different row orders — align by ID); cell types for 2,606 |
| Larval metadata (Stage 1 features) | neurodata/bilateral-connectome | `ext/neurodata_bilateral-connectome/data/elife/meta_data.csv` | 3,591 neurons (covers all 2,952): **lineage** (186 lineages), hemisphere, L/R pair IDs, axon laterality, classes, incomplete/defect flags |
| Larval transmitter labels (Stage 1 targets) | funkelab/drosophila_neurotransmitters (community ground truth) → mapped by me | `data/larval_nt_labels.csv` (raw: `ext/funkelab_drosophila_neurotransmitters/gt_data.csv`) | 804 larval entries; **578 brain-graph neurons labeled**: ACh 475, GABA 52, Glu 34, DA 14, OA 7, 5-HT 4. Unmatched entries are nerve-cord neurons |
| Adult pretraining / sign transfer | FlyWire annotations (Schlegel et al. 2024) | `ext/flyconnectome_flywire_annotations/supplemental_files/` | 139,248 adult neurons: predicted NT (138,646), known NT (87,837), hemilineage (37,542), cell types |
| Adult pretraining graph | Shiu et al. 2024 adult brain model | `ext/philshiu_Drosophila_brain_model/Connectivity_783.parquet` | 15.1M connections with synapse counts and excitatory/inhibitory sign; also model code (reference for a dynamical model) |
| Adult transmitter ground truth | funkelab/drosophila_neurotransmitters | same file as above | 5,303 adult entries with evidence and source |
| Reference code | mwinding/connectome_tools, mwinding/connectome_analysis | `ext/mwinding_*` | Original signal-cascade code, lineage-by-cluster matrix, hemisphere and cross-midline data |

## Not obtainable from this workspace

The workspace can reach only GitHub and package registries. These hosts are blocked: Dryad, Zenodo, Janelia, FlyWire/Codex, NCBI, PMC, bioRxiv, eLife CDN, Virtual Fly Brain.

| Plan item | Dataset | Why missing | Route |
|---|---|---|---|
| Stage 2 training (activity) | Larval optogenetic calcium imaging (Dryad doi:10.5061/dryad.t4b8gtj77) | Blocked host; 146 GB vs ~20 GB free disk | Download locally and upload a subset or the processed traces |
| Stage 2 training (behavior) | Vogelstein 2014 activation screen; Masson 2020 inactivation screen | Janelia/PMC blocked | Supplementary tables can be attached; summary results can be curated via web reading |
| Line → neuron mapping | Meissner 2024 larval split-GAL4 collection | Janelia blocked | Attach the line table, or curate per paper |
| Validation set | Published larval silencing/ablation results (~30–50 cases) | Not a download: needs curation from papers | Next step (via web reading) |
| Stage 3 | Larval nerve-cord reconstructions; adult MANC | Virtual Fly Brain/neuPrint blocked; no complete larval nerve-cord connectome found | Attach exports if needed |
| Optional | Larval scRNA atlas | NCBI blocked; not linked to connectome IDs | Low priority |

## Libraries installed
torch 2.15.0 (CUDA build, running on CPU; no GPU here), torch_geometric 2.8.1 (RGCN smoke test passed), scikit-learn 1.9.1, pyarrow 26.0.1, pandas, numpy, scipy, networkx, matplotlib, tqdm.

## Caveats noticed
- The transmitter labels are heavily acetylcholine (82%); inhibitory classes are small (GABA 52, Glu 34), so Stage 1 needs class weighting and pair-aware splits.
- The bilateral-connectome metadata has 3,591 rows; filter to the 2,952 neurons in the matrices.
- The labels mix immunostaining, lineage-based inference and other evidence; keep the `evidence` column to weight or filter.
