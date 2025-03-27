# _L.mulieris_ and _L.jensenii_ Design Document

Max Bates, Shreya Bhai, Samiah Iqbal, and Junelle Saroca

## Overview

Microbiomes are communities of microorganisms that occupy specific areas of the body. The human body has many distinct microbiomes, however, the most significant microbiome is the gut microbiome. In terms of the gut microbiome, these microorganisms, also known as microbiota, interact with the body’s cells in the large intestine through chemical signaling and they also play a role in nutrient digestion (Wood et al. 2025). Additionally, metagenomics is the genetic analysis of genomes in environmental samples (Thomas et al. 2012). It enables researchers to study these communities and understand their functions. Within metagenomics, metagenomes represent the total genetic content of all microbiota in a sample. A type of sequencing is shotgun metagenomic sequencing, it is a technique that allows researchers to determine the DNA sequence of organisms (NIH et. al 2025). This technique is important as it allows for the identification of individual species within these microbial communities. It gives us an understanding of the microbial diversity within the human body. 

Both _Lactobacillus mulieris_ and _Lactobacillus jensenii_ are dominant members of the healthy female urogenital microbiome. However, _L.mulieris_ is a recently recognized species. But, both species share identical 16S rRNA sequences, making them difficult to differentiate. Average nucleotide identity (ANI) analysis has further identified eight _L. jensenii_ strains that may be reclassified as _L. mulieris_ (Putonti et. al 2020). This project aims to assess whether these species are also present in the gastrointestinal (GI) tract. The interest of these two species in the GI tract, especially _L. jensenii_, is important as it might help the body digest food, absorb nutrients, and fight off pathogens (WebMD).

Using the HumanMetagenomeDB, SRA run IDs for fecal metagenomes from healthy females will be retrieved. Reference genomes for _L. mulieris_ and _L.jensenii_ will then be used as “bait” in Sylph’s genome-to-metagenome containment analysis, which leverages zero-inflated Poisson k-mer statistics. Sylph uses a statistical method to estimate k-mer containment for low coverage genomes. There are other programs such as Kraken and MetaPhlAn, however, Sylph is used as it is more precise in species-level profiling, it is 50x faster than other methods, and it gives accurate ANI estimates (Shaw et. al 2024). We will determine the presence of these species in the GI tract, this will offer insights into their broader role in gut health and in the overall well-being, including immune function and mental health.

## **References**

[Comparative Study Between The Two Species](https://pubmed.ncbi.nlm.nih.gov/32817455/)

[Sylph - GitHub](https://github.com/bluenote-1577/sylph)

[Shotgun Sequencing](https://www.genome.gov/genetics-glossary/Shotgun-Sequencing#:~:text=Definition&text=Shotgun%20sequencing%20is%20a%20laboratory,fragments%20that%20are%20sequenced%20individually)

[Metagenomics](https://pmc.ncbi.nlm.nih.gov/articles/PMC3351745/)

[Why care about Metagenomics?](https://www.cosmosid.com/blog/why-is-metagenomics-important/#:~:text=Simply%20put%2C%20it's%20because%20metagenomics,understanding%20of%20the%20microbial%20world)

[Gut Microbiome](https://news.uchicago.edu/explainer/how-microbiome-affects-human-health-explained)

[Lactobacillus Jensenii](https://www.webmd.com/vitamins/ai/ingredientmono-1677/lactobacillus-jensenii)

## Context

Understanding the presence of specific species within microbiomes is crucial for assessing their role in human health. _Lactobacillus mulieris_ and _Lactobacillus jensenii_ are dominant in the healthy female urogenital microbiome, yet their presence in the GI tract remains uncertain. This project will address this by using the HumanMetagenomeDB to retrieve SRA run IDs for fecal metagenomes from healthy females. Reference genomes for both species will then be used as “bait” in Sylph’s genome-to-metagenome containment average nucleotide identity analysis. Sylph is used as it is more precise in species-level profiling, it is 50x faster than other methods, and it gives accurate ANI estimates. This approach will help determine whether these species extend beyond the urogenital tract. Identifying their presence in the GI tract may offer insights into their potential role in gut health and the overall well-being of the human body.

## Goals

**Goals:**
* Provide an efficient, contained solution to finding _L. jensenii_ and _L. mulieris_ in a Human Female GI microbiome
* Return and interpret ANI results
* Return probabilities of _L. jensenii_ and _L. mulieris_ being present in Female fecal samples in HumanMetagenomeDB

**Non-goals:**
* Visualize output data
* Analyze Male and non-GI microbiomes
* Store all genomes that are being compared to the reference genomes
* Compare Sylph to other similar tools


## Proposed Solutions
**Steps:**

1. Download SRA run ID from the HumanMetagenomeDB
* Filters: “HMgDB Sample Site 1”: “gut”, “HMgDB Diagnosis”: “control”, “Sex”: “female”
* Download the 482 metagenomes as a CSV file
* Parse to filter relevant columns necessary in Python code 
* Download “bait” reference genomes of _L.mulieris_ and _L.jensenii_ from NCBI
   * From NCBI, we retrieved the refseq genomes using "datasets" and input that to the terminal
   * Unzip the dataset

2. Python Script
* Iterate through the list of SRA run IDs, process one at a time
* Download the metagenome data in a FASTQ format
* Run Sylph to compare metagenome with the reference genomes of _L.mulieris_ and _L.jensenii_
* Store and log results of Sylph that contains the results of average nucleotide identity (ANI)
* Delete processed SRA data to free up space
* Continue to loop through all 482 metagenomes

3. Results in CSV file
* SRA Run ID
* ANI score for both _L.mulieris_ and _L.jensenii_
* Confidence threshold for presence/absence of the reference genomes

4. Analyze results
* Identify which metagenomes show evidence of _L.mulieris_ and _L.jensenii_
* Summarize findings that either support or do not support the hypothesis

**Flowchart**

<img width="658" alt="Screenshot 2025-03-19 at 4 19 33 PM" src="https://github.com/user-attachments/assets/a6dcf0bb-29a7-4f8b-bd4f-7bfe33fa29d6" />


## Milestones
<img width="845" alt="Screenshot 2025-03-19 at 1 58 41 PM" src="https://github.com/user-attachments/assets/bbe088cb-e51b-4bf5-bae3-b3189a95cc5e" />

