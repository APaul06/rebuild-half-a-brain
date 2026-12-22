# Data sources

Every dataset used in this project, where it came from, its licence, and how to cite it.
No data files are committed to this repository; see "Getting the data" below.

---

## 1. Larval *Drosophila* brain connectome

**Used for:** the primary analysis — connectivity matrices (`aa`, `ad`, `da`, `dd`, `all-all`),
cell-type annotations, and left/right twin pair assignments.

**Files:** `Supplementary-Data-S1/` (`*_connectivity_matrix.csv`, `annotations.csv`,
`inputs.csv`, `outputs.csv`)

**Cite:**

> Winding M, Pedigo BD, Barnes CL, Patsolic HG, Park Y, Kazimiers T, Fushiki A,
> Andrade IV, Khandelwal A, Valdes-Aleman J, Li F, Randel N, Barsotti E, Correia A,
> Fetter RD, Hartenstein V, Priebe CE, Vogelstein JT, Cardona A, Zlatic M (2023).
> The connectome of an insect brain. *Science* 379(6636): eadd9330.
> https://doi.org/10.1126/science.add9330

---

## 2. Larval neuron metadata (hemisphere, lineage, pair IDs)

**Used for:** hemisphere assignment, lineage grouping, and the curated left/right
pairings used to define twin pairs.

**Files:** `meta_data.csv`

**Source:** https://github.com/neurodata/bilateral-connectome

**Cite:**

> Pedigo BD, Powell M, Bridgeford EW, Winding M, Priebe CE, Vogelstein JT (2023).
> Generative network modeling reveals quantitative definitions of bilateral symmetry
> exhibited by a whole insect brain connectome. *eLife* 12: e83739.
> https://doi.org/10.7554/eLife.83739

---

## 3. Larval neurotransmitter ground truth

**Used for:** the labelled subset (578 neurons) used to train and evaluate the sign model.

**Files:** `gt_data.csv`, `larval_nt_labels.csv` (derived)

**Source:** https://github.com/funkelab/drosophila_neurotransmitters

**Note:** labels combine immunostaining, lineage-based inference and other evidence.
The `evidence` column is retained so that label quality can be filtered or weighted.

---

## 4. Adult *Drosophila* connectivity

**Used for:** the cross-species replication of the hemisphere rebuild result.

**Files:** `Connectivity_783.parquet`, optionally `Completeness_783.csv`

**Obtained from:** https://github.com/philshiu/Drosophila_brain_model
(repository code is MIT licensed; the connectivity data within it is FlyWire data and
carries FlyWire's licence — see below)

**Cite the resource it came from:**

> Shiu PK, Sterne GR, Spiller N, Franconville R, Sandoval A, Zhou J, Simha N,
> Kang CH, Yu S, Kim JS, Dorkenwald S, Matsliah A, Schlegel P, Yu S-C, McKellar CE,
> Sterling A, Seung HS, Murthy M, Bidaye SS, Hampel S, Seeds AM, Scott K (2024).
> A *Drosophila* computational brain model reveals sensorimotor processing.
> *Nature* 634: 210–219. https://doi.org/10.1038/s41586-024-07763-9

**And cite the underlying connectome (required — see section 6):**

> Dorkenwald S, Matsliah A, Sterling AR, Schlegel P, Yu S-C, McKellar CE, et al.
> (2024). Neuronal wiring diagram of an adult brain. *Nature* 634: 124–138.
> https://doi.org/10.1038/s41586-024-07558-y

---

## 5. Adult neuron annotations

**Used for:** cell types, hemisphere side and super-class, from which the 3,315
central-brain left/right twin pairs were matched.

**Files:** `Supplemental_file1_neuron_annotations.tsv`

**Cite:**

> Schlegel P, Yin Y, Bates AS, Dorkenwald S, Eichler K, Brooks P, Han DS, Gkantia M,
> dos Santos M, Munnelly EJ, et al.; FlyWire Consortium; Costa M, Seung HS, Murthy M,
> Hartenstein V, Bock DD, Jefferis GSXE (2024). Whole-brain annotation and
> multi-connectome cell typing of *Drosophila*. *Nature* 634(8032): 139–152.
> https://doi.org/10.1038/s41586-024-07686-5

---

## 6. FlyWire licence and attribution requirements

FlyWire's public release data is made available under **CC BY-NC 4.0**
(attribution required, non-commercial use only). Sections 4 and 5 above are both
FlyWire-derived and fall under this licence.

FlyWire's citation guidelines (https://flywire.ai/guidelines) additionally require:

- Citing Dorkenwald et al. and the website **flywire.ai**
- Citing the underlying EM image volume, released under CC BY-NC 4.0:

> Zheng Z, Lauritzen JS, Perlman E, Robinson CG, Nichols M, Milkie D, Torrens O,
> Price J, Fisher CB, Sharifi N, et al. (2018). A complete electron microscopy volume
> of the brain of adult *Drosophila melanogaster*. *Cell* 174(3): 730–743.
> DOI: **[verify before submission]**

- The following acknowledgement:

> We thank the Princeton FlyWire team and members of the Murthy and Seung labs for
> development and maintenance of FlyWire (supported by BRAIN Initiative grant
> MH117815 to Murthy and Seung).

If you browse or query data through Codex, also cite
http://dx.doi.org/10.13140/RG.2.2.35928.67844

If transmitter predictions from the FlyWire classifier are used anywhere
(the `top_nt` column), Eckstein et al. must also be cited —
"Neurotransmitter classification from electron microscopy images at synaptic sites
in *Drosophila melanogaster*" — DOI: **[verify before submission]**.

FlyWire maintains a table of which papers apply to which data products; check it
against the final set of files used before submitting.

---

## Getting the data

Data files are not committed to this repository, both because of their size and
because they are other people's data to distribute. To obtain them:

```bash
# Adult connectivity (~100 MB)
git clone --depth 1 https://github.com/philshiu/Drosophila_brain_model
# then move Connectivity_783.parquet and Completeness_783.csv into data/

# Larval metadata
git clone --depth 1 https://github.com/neurodata/bilateral-connectome
# then copy data/elife/meta_data.csv into data/
```

The larval connectome supplementary data and the adult annotation table come from the
supplementary material of the papers cited in sections 1 and 5 respectively.

---

## Note on DOIs

Two DOIs above are marked **[verify before submission]**. Resolve every DOI in this
file against the publisher's record before any manuscript or preprint goes out —
a DOI that leads to the wrong paper is the first error a reader finds.
