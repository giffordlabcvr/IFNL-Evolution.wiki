IFNL-Evolution: A Reproducible Resource for the Evolutionary Genomics of Interferon Lambda Genes
-----------------------------------------------------------------------------------------------

*Curated sequences, alignments, and phylogenies for exploring IFNλ diversity across vertebrates.*

## Why this resource matters
Interferon lambda (IFNλ) genes are multi-copy, rapidly evolving, and prone to recombination, making them difficult to align and analyse reproducibly. Misaligned datasets have contributed to controversies in their evolutionary history.
 
**IFNL-Evolution** addresses this challenge by providing a curated, open, and reproducible framework. Using GLUE’s **reference-constrained alignment system**, the resource enforces standardisation across datasets while retaining flexibility for new data. Combined with phylogenetic structure, functional annotations, and a Dockerised environment, IFNL-Evolution enables reproducible evolutionary analyses and collaborative refinement of alignments.

## Background
**IFNλ biology**  
IFNλs (IFNλ1–4) mediate antiviral defence at epithelial surfaces. Their restricted receptor distribution enables localised immunity with limited inflammation. Variation in IFNλs has been linked to infection outcomes and treatment responses, making their diversity of biomedical relevance.

**GLUE framework**  
[GLUE](http://glue-tools.cvr.gla.ac.uk/) is an open toolkit for sequence data management and comparative genomics. GLUE projects integrate sequences, multiple alignments, gene annotations, and metadata within a relational database. **IFNL-Evolution** applies this framework to interferon lambda genes.

## Features
- **Curated database**: Comprehensive set of IFNλ sequences with metadata.  
- **Reference-constrained alignments**: Standardised, reproducible comparisons across taxa.  
- **Phylogenetic framework**: Structured exploration of IFNλ diversity.  
- **Functional annotations**: Motifs, structural elements, and receptor-binding sites.  
- **Dockerised reproducibility**: All analyses (phylogenies, glycosylation scanning, entropy measures, selection tests) are reproducible via containerised workflows.  

## Usage
With **IFNL-Evolution** you can:
- Explore IFNλ diversity across vertebrate genomes.  
- Reproduce alignments and phylogenies underlying published analyses.  
- Map sequence variation onto protein structures.  
- Compare results across studies in a standardised framework.  
- Extend the resource with new sequences or analyses.  

For installation and usage guides, see the [Requirements](./Requirements), [Docker Installation](./Docker-Installation), and [Usage Overview](./Usage-Overview) pages in this Wiki.

## Data sources
- [NCBI Nucleotide](https://www.ncbi.nlm.nih.gov/nuccore)  
- [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy)  
- [Protein Data Bank](https://www.rcsb.org)  

## Contributing
We welcome contributions from the community! Please see our [Contribution Guidelines](./md/CONTRIBUTING.md).  

[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](./md/code_of_conduct.md)

## License
Licensed under the [GNU Affero General Public License v3.0](https://www.gnu.org/licenses/agpl-3.0.en.html).

## Contact
- Issues and feature requests: [GitHub issue tracker](https://github.com/giffordlabcvr/IFNL-Evolution/issues)  
- Scientific enquiries: [Robert J. Gifford, Stellenbosch University]  

* * * * *