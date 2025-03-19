# L.mulieris and L.jensenii Design Document

Max Bates, Shreya Bhai, Samiah Iqbal, and Junelle Saroca

## Overview

Microbiomes are communities of microorganisms that occupy specific areas of the body. The human body has many distinct microbiomes, however, the most significant microbiome is the gut microbiome. In terms of the gut microbiome, these microorganisms, also known as microbiota, interact with the body’s cells in the large intestine through chemical signaling and they also play a role in nutrient digestion. Additionally, metagenomics is the genetic analysis of genomes in environmental samples. It enables researchers to study these communities and understand their functions. Within metagenomics, metagenomes represent the total genetic content of all microbiota in a sample. A type of sequencing is shotgun metagenomic sequencing, it is a technique that allows researchers to determine the DNA sequence of organisms. This technique is important as it allows for the identification of individual species within these microbial communities. It gives us an understanding of the microbial diversity within the human body.

Both _Lactobacillus mulieris_ and _Lactobacillus jensenii_ are dominant members of the healthy female urogenital microbiome. However, _L. mulieris_ is a recently recognized species. But, both species share identical 16S rRNA sequences, making them difficult to differentiate. Average nucleotide identity (ANI) analysis has further identified eight _L. jensenii_ strains that may be reclassified as _L. mulieris_. This project aims to assess whether these species are also present in the gastrointestinal (GI) tract. The interest of these two species in the GI tract, especially _L. jensenii_, is important as it might help the body digest food, absorb nutrients, and fight off pathogens.
 
Using the HumanMetagenomeDB, SRA run IDs for fecal metagenomes from healthy females will be retrieved. Reference genomes for _L. mulieris_ and _L. jensenii_ will then be used as “bait” in Sylph’s genome-to-metagenome containment analysis, which leverages zero-inflated Poisson k-mer statistics. Sylph uses a statistical method to estimate k-mer containment for low coverage genomes. There are other programs such as Kraken and MetaPhlAn, however, Sylph is used as it is more precise in species-level profiling, it is 50x faster than other methods, and it gives accurate ANI estimates. We will determine the presence of these species in the GI tract, this will offer insights into their broader role in gut health and in the overall well-being, including immune function and mental health.

## **References**

## Context

Understanding the presence of specific species within microbiomes is crucial for assessing their role in human health. _Lactobacillus mulieris_ and _Lactobacillus jensenii_ are dominant in the healthy female urogenital microbiome, yet their presence in the GI tract remains uncertain. This project will address this by using the HumanMetagenomeDB to retrieve SRA run IDs for fecal metagenomes from healthy females. Reference genomes for both species will then be used as “bait” in Sylph’s genome-to-metagenome containment average nucleotide identity analysis. Sylph is used as it is more precise in species-level profiling, it is 50x faster than other methods, and it gives accurate ANI estimates. This approach will help determine whether these species extend beyond the urogenital tract. Identifying their presence in the GI tract may offer insights into their potential role in gut health and the overall well-being of the human body.

## Goals

**Goals:**
* Provide an efficient, contained solution to finding _L. jensenii_ and _L. mulieris_ in a Human Female GI microbiome
* Return and interpret ANI results
* Return probabilities of _L. jensenii_ and _L. mulieris_ being present in Female fecal samples in HumanMetagenomeDB

**Non-goals:**
* No need to visualize output data
* Analyze Male and non-GI microbiomes


## Proposed Solutions
**Steps:**



**Flowchart**


<img width="715" alt="Screenshot 2025-03-18 at 7 08 56 PM" src="https://github.com/user-attachments/assets/33144d21-3315-4cf8-93c3-ebd548b9338c" />



## Milestones


