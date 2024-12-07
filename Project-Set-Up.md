This document describes the bespoke setup of the IFNL-GLUE project, capturing all project-specific customizations that extend the core GLUE framework for the analysis of interferon lambda (IFNL) gene sequences.

* * * * *

Project-Specific Schema Extensions
----------------------------------

### Sequence Table Extensions

The `sequence` table is extended with the following fields to capture detailed information about gene sequences, host taxonomy, glycosylation sites, and other relevant attributes:

#### Gene Sequence Details

-   **gene_name** (VARCHAR 100): The name of the gene associated with the sequence.

-   **gene_id** (VARCHAR 50): A unique identifier for the gene.

-   **clade** (VARCHAR 50): The clade to which the sequence belongs.

-   **length** (INTEGER): The length of the sequence in nucleotides.

-   **pubmed_id** (VARCHAR 50): A reference to the PubMed identifier for the publication associated with the sequence.

#### Host Species Taxonomy

-   **species** (VARCHAR 100): The scientific name of the host species.

-   **species_superorder** (VARCHAR 100): The superorder of the host species.

-   **species_order** (VARCHAR 100): The taxonomic order of the host species.

-   **species_family** (VARCHAR 100): The taxonomic family of the host species.

-   **species_genus** (VARCHAR 100): The taxonomic genus of the host species.

#### Glycosylation Sites

These fields record potential glycosylation sites identified in the sequence:

-   **glycosylation_o1** (VARCHAR 50): Glycosylation site 1.

-   **glycosylation_o2** (VARCHAR 50): Glycosylation site 2.

-   **glycosylation_o3** (VARCHAR 50): Glycosylation site 3.

-   **glycosylation_o4** (VARCHAR 50): Glycosylation site 4.

-   **glycosylation_o5** (VARCHAR 50): Glycosylation site 5.

-   **glycosylation_o6** (VARCHAR 50): Glycosylation site 6.

#### Mammalian B-N Terminus

-   **mammalian_b_n_terminus** (VARCHAR 50): Annotation of the B-N terminus for mammalian sequences.

### Feature Coverage Table

The `member_floc_note` table is used to store feature coverage information for sequences. It is extended with the following field:

-   **ref_nt_coverage_pct** (DOUBLE): The percentage of nucleotide coverage for the sequence feature relative to the reference sequence.

* * * * *

Sequence Data
-------------

Sequences in IFNL-GLUE are grouped into discrete sources with explanatory labels. GLUE supports importing sequences from FASTA or GenBank XML formats. The included sources are as follows:

### Reference Sequences

-   **ncbi-refseqs**: Contains reference sequences for each major clade of IFNL.

### Host-Based Groupings

These sources group IFNL sequences by vertebrate host class:

-   **ncbi-curated-aves**: Sequences from avian hosts.

-   **ncbi-curated-mammalia-a**: Mammalian sequences (subset A).

-   **ncbi-curated-mammalia-b**: Mammalian sequences (subset B).

-   **ncbi-curated-testudines**: Sequences from turtles and related species.

### IFNL Pseudogenes

The IFNL pseudogene sequences (IFNL-PSI) are not available in GenBank and are provided in FASTA format:

-   **fasta-curated-mammalia-a**: Curated mammalian pseudogene sequences (subset A).

-   **fasta-curated-mammalia-b**: Curated mammalian pseudogene sequences (subset B).

-   **fasta-refseqs**: Reference pseudogene sequences.

* * * * *


Sequence-Associated Metadata
----------------------------

Sequences in the IFNL-GLUE project are linked to detailed tabular data, providing rich contextual information. Below is an example header row and a single data row from the data file for the `ncbi-refseqs` source (clade master references):

| id | gene_name | gene_clade | gene_id | species | reference_id | Vertebrate_class | Superorder | Species_order | Family | Genus | protein_accession | ref |
| NM_001171763 | IFNL-Anura-1 | 1 | Anura | Xenopus tropicalis | REF_IFNL_Anura_1 | Amphibia | Batrachia | Anura | Pipidae | Xenopus |\
 |\
 |

### Tabular Data Files

The tabular data files, which link sequences to metadata, are organized into two folders:

#### refseq-core

-   [ifnl-refseq-side-data.tsv](https://github.com/giffordlabcvr/IFNL-Evolution/blob/master/tabular/refseq-core/ifnl-refseq-side-data.tsv)

-   ifnl-refseq-side-data.xlsx

#### refseq-lineage

-   [ifnl-curated-side-data-aves.tsv](https://github.com/giffordlabcvr/IFNL-Evolution/blob/master/tabular/refseq-lineage/ifnl-curated-side-data-aves.tsv)

-   ifnl-curated-side-data-aves.xlsx

-   [ifnl-curated-side-data-mammalia-a.tsv](https://github.com/giffordlabcvr/IFNL-Evolution/blob/master/tabular/refseq-lineage/ifnl-curated-side-data-mammalia-a.tsv)

-   ifnl-curated-side-data-mammalia-a.xlsx

-   [ifnl-curated-side-data-mammalia-b.tsv](https://github.com/giffordlabcvr/IFNL-Evolution/blob/master/tabular/refseq-lineage/ifnl-curated-side-data-mammalia-b.tsv)

-   ifnl-curated-side-data-mammalia-b.xlsx

-   [ifnl-curated-side-data-testudines.tsv](https://github.com/giffordlabcvr/IFNL-Evolution/blob/master/tabular/refseq-lineage/ifnl-curated-side-data-testudines.tsv)

-   ifnl-curated-side-data-testudines.xlsx

* * * * *

Feature Definitions
-------------------

The IFNL-GLUE project includes a comprehensive set of genome feature definitions to annotate and analyze interferon lambda sequences. These features are hierarchically organized and include detailed metadata. Below is an overview:

### Whole Locus and Subfeatures

-   **whole_locus**: Represents the entire locus.

    -   Metatag: `INFORMATIONAL = true`

-   Subfeatures:

    -   **exon1**: Exon 1.

    -   **intron1**: Intron 1.

    -   **exon2**: Exon 2.

    -   **intron2**: Intron 2.

    -   **exon3**: Exon 3.

    -   **exon4**: Exon 4.

    -   **intron4**: Intron 4.

    -   **exon5**: Exon 5.

### mRNA and Open Reading Frame (ORF)

-   **mRNA**: Represents messenger RNA.

    -   Metatags:

        -   `INFORMATIONAL = true`

        -   `INCLUDE_IN_SUMMARY = true`

    -   Display Name: "messenger RNA"

-   Subfeatures:

    -   **orf**: Represents the open reading frame.

        -   Metatags:

            -   `OWN_CODON_NUMBERING = true`

            -   `INCLUDE_IN_SUMMARY = true`

            -   `CODES_AMINO_ACIDS = true`

### mRNA Exons and Combinations

-   Individual Exons:

    -   **mRNA_exon1**: Exon 1 (mRNA).

    -   **mRNA_exon2**: Exon 2 (mRNA).

    -   **mRNA_exon3**: Exon 3 (mRNA).

    -   **mRNA_exon4**: Exon 4 (mRNA).

    -   **mRNA_exon5**: Exon 5 (mRNA).

    -   **mRNA_exon6**: Exon 6 (mRNA).

-   Combined Exons:

    -   **mRNA_exon1+2**: Exons 1+2 (mRNA).

    -   **mRNA_exon1+2+3**: Exons 1+2+3 (mRNA).

    -   **mRNA_exon3+4+5+6**: Exons 3+4+5+6 (mRNA).

### Subdomains within the ORF

-   Structural and Functional Regions:

    -   **SP**: Signal peptide.

    -   **n-term**: N-terminal extension.

    -   **N-helix**: Helix A.

    -   **loop1**, **loop2**, **loop3**, **loop4**, **loop5**, **loop6**: Loop regions.

    -   **helix-b**, **helix-c**, **helix-d**, **helix-e**, **helix-f**: Helices B-F.

    -   **c-term**: C-terminal extension.

-   Binding and Functional Domains:

    -   **non_receptor_binding**: Non-receptor binding region.

    -   **ifnlr1_binding_surface**: IFNLR1 receptor binding face.

    -   **ifnlr2_binding_surface**: IL10R2 receptor binding face.

    -   **il10r1r2_binding_surface**: IL10R1 and IL10R2 receptor binding face.

    -   **non_receptor**: Non-receptor binding residues.

    -   **receptor_binding**: Receptor-binding residues.

    -   **buried_residues**: Buried residues.

    -   **exposed_residues**: Exposed residues.

    -   **exposed_nonbinding_residues**: Exposed non-receptor binding residues.

### Metatag Descriptions

-   `CODES_AMINO_ACIDS`: Indicates that the feature codes for amino acids.

-   `OWN_CODON_NUMBERING`: Specifies that the feature has its own codon numbering system.

-   `INCLUDE_IN_SUMMARY`: Includes the feature in summary reports.

-   `INFORMATIONAL`: Marks the feature as informational.

* * * * *


Reference Sequences
-------------------

The IFNL-GLUE project includes a set of reference sequences that are annotated with feature locations to facilitate comparative analysis. These sequences represent major clades and key taxonomic groups. Below is the list of reference sequences:

### Mammalia

-   **REF_IFNL_Mammal_b_MASTER** (NCBI RefSeq: NM_001346937): Human IFNL3.

-   **REF_IFNL_Mammal_a** (NCBI RefSeq: NM_001276254): Human IFNL1.

### Sauria

-   **REF_IFNL_Crocodylia_1** (NCBI RefSeq: XM_014607441): Alligator mississippiensis.

-   **REF_IFNL_Crocodylia_2** (NCBI RefSeq: XM_025202241): Alligator sinensis.

-   **REF_IFNL_Testudines_1** (NCBI RefSeq: XM_008173201): Chrysemys.

-   **REF_IFNL_Testudines_2** (NCBI RefSeq: XM_025186888): Pelodiscus.

-   **REF_IFNL_Aves** (NCBI RefSeq: NM_001310792): Mallard.

-   **REF_IFNL_Lepidosauria_1** (NCBI RefSeq: XM_026688830): Notechis.

### Amphibians

-   **REF_IFNL_Anura** (NCBI RefSeq: NM_001171763): Xenopus tropicalis.

### Cartilaginous Fish

-   **REF_IFNL_Chondrichthyes** (FASTA: IFNL_Scyliorhinus): Catshark.

* * * * *


Alignments
----------

Alignments in the IFNL-GLUE project provide a foundational framework for comparative genomic analyses. They include both unconstrained and constrained alignments, constructed and linked hierarchically to reflect taxonomic relationships.

### Unconstrained Alignments

The unconstrained alignments were carefully composed using codon-aware alignment methods and were edited and viewed using Se-Al. No sequences were deleted during this process, preserving the integrity of the dataset.

### Constrained Alignments

Constrained alignments restrict the coordinate space to the reference sequence and are derived from the unconstrained alignments. These alignments are hierarchically organized to reflect taxonomic relationships:

#### Root Alignment

-   **AL_IFNL_ROOT**: Root alignment constrained to the reference sequence **REF_IFNL_Mammal_b_MASTER**.

    -   Includes:

        -   Members from **ncbi-refseqs**.

        -   Members from **fasta-refseqs**.

#### Derived Alignments

From the root alignment, taxonomically specific alignments are extracted:

-   **AL_IFNL_MAMMAL_A**: Derived for sequences linked to **REF_IFNL_Mammal_a**.

    -   Members include sequences with the gene name "IFNL-Mammalia-A".

-   **AL_IFNL_MAMMAL_B**: Derived for sequences linked to **REF_IFNL_Mammal_b_MASTER**.

    -   Members include sequences with the gene name "IFNL-Mammalia-B".

#### Segment Derivation

Constrained alignments were further refined by deriving segments from the unconstrained alignments:

-   **AL_IFNL_ROOT**: Segments derived from **AL_UNC_IFNL_ROOT_MASTER**.

-   **AL_IFNL_MAMMAL_A**: Segments derived from **AL_UNC_IFNLA_mRNA**.

-   **AL_IFNL_MAMMAL_B**: Segments derived from **AL_UNC_IFNLB_mRNA**.

* * * * *


Summary
-------

These project-specific schema extensions, sequence data, metadata, feature definitions, reference sequences, and alignments provide a robust framework for detailed analysis and annotation of interferon lambda gene sequences in the IFNL-GLUE project. The flexibility and organization of these customizations support a wide range of biological and taxonomic insights.

* * * * *
