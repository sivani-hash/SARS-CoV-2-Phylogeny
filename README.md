# Evolutionary Divergence of Coronavirus Spike Proteins

## Project Overview
### Aim
To computationally analyze and visualize the evolutionary divergence of coronavirus spike glycoproteins using Biopython and Clustal Omega multiple sequence alignment, pinpointing specific sequence insertions linked to SARS-CoV-2 transmissibility.

### Data Source
Amino acid sequences were retrieved from NCBI GenBank in FASTA format (see [`raw_data/`](raw_data/)):
* **SARS-CoV-2** (Wuhan Human, `YP_009724390.1`, 1,273 aa)
* **RaTG13** (Bat Coronavirus, `QHR63300.2`, 1,269 aa)
* **BANAL-like** (Bat Coronavirus, `XBU76397.1`, 1,265 aa)
* **SARS-CoV-1** (2003 Human, `AAP13441.1`, 1,255 aa)
* **MERS-CoV** (Human Outgroup, `YP_009047204.1`, 1,353 aa)

### Biological Question
How does the evolutionary relationship of the spike glycoprotein—specifically the acquisition of the `PRRA` polybasic furin cleavage insertion—distinguish SARS-CoV-2 from its closest bat sarbecovirus relatives and earlier human coronaviruses?

## Installation & Reproducibility
```bash
git clone https://github.com/sivani-hash/SARS-CoV-2-Phylogeny.git
cd SARS-CoV-2-Phylogeny
pip install -r requirements.txt
```

### Workflow Steps
1. Combine raw FASTA files into `raw_data/combined.fasta` using [`codes/MSA_combining.ipynb`](codes/MSA_combining.ipynb).
2. Perform Multiple Sequence Alignment (MSA) with Clustal Omega (exported in Clustal format as [`clustalw.aln`](clustalw.aln)).
3. Build an outgroup-rooted Neighbor-Joining phylogenetic tree (rooted on `MERS-CoV`, `YP_009047204.1`) with [`codes/tree_building.ipynb`](codes/tree_building.ipynb).
4. Index the MSA and extract the `PRRA` furin cleavage locus with [`codes/PRRA.ipynb`](codes/PRRA.ipynb).

## Results Overview
### 1. Outgroup-Rooted Phylogenetic Analysis
![Evolutionary Divergence of Coronavirus Spike Proteins](coronavirus_p_tree.png)
*Fig 1: Neighbor-Joining tree of five coronavirus spike proteins rooted on the Merbecovirus outgroup (MERS-CoV).*

* **Bat Sarbecovirus Clustering:** SARS-CoV-2 clusters tightly with bat coronaviruses RaTG13 and BANAL-like with short branch lengths, reflecting high amino-acid identity.
* **SARS-CoV-1 Divergence:** Although SARS-CoV-1 also binds human ACE2, it branches separately from the SARS-CoV-2 / RaTG13 / BANAL-like clade.
* **MERS-CoV Outgroup:** Explicitly rooting on MERS-CoV places the Merbecovirus outgroup cleanly at the base of the tree, separated by a long genetic distance from the four Sarbecoviruses.

### 2. Furin Cleavage Site Alignment (`PRRA` Motif)
Programmatic indexing of [`clustalw.aln`](clustalw.aln) via [`codes/PRRA.ipynb`](codes/PRRA.ipynb) isolates the S1/S2 cleavage junction across all five strains:

```text
--- Furin Cleavage Site Alignment ---

YP_009724390.1  | TQTNSPRRARSVASQ  <-- SARS-CoV-2 (Wuhan Human)
QHR63300.2      | TQTNS----RSVASQ  <-- RaTG13 (Bat Ancestor)
XBU76397.1      | TQTNS----RSVASQ  <-- BANAL-like (Bat Ancestor)
AAP13441.1      | TVSLLR----STSQK  <-- SARS-CoV-1 (2003 Human)
YP_009047204.1  | TPSTLTPRSVRSVPG  <-- MERS-CoV (Human)
```

Only SARS-CoV-2 contains the four-residue `PRRA` insertion immediately upstream of the `RSVAS` cleavage motif, enabling proteolytic priming by host furin proteases during viral entry.

## Future Directions & Limitations
* **Dataset Scale:** Expand from 5 representative sequences to broader NCBI Virus / GISAID cohorts.
* **Model Sophistication:** Compare identity-distance Neighbor-Joining against Maximum Likelihood (e.g., IQ-TREE / RAxML with LG/WAG substitution models) and bootstrap support.
* **Structural Mapping:** Map the `PRRA` loop onto 3D spike trimer structures in PyMOL or ChimeraX.
