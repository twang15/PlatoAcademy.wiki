### RNA sequencing: provide data on cell differential gene expression
0. [StatQuest: A gentle introduction to RNA-seq](https://www.youtube.com/watch?v=tlf6wYJrwKY)
1. Protocol (Illumina)
* * Step 1: isolate the RNA
* * Step 2: Break the RNA into small Fragments
* * Step 3: Convert the RNA fragments into double-stranded DNA
* * Step 4: Add sequencing adaptors. The adaptors do two things:
* * * allowing sequencing machine to recognize the fragments
* * * Allow you to sequence different samples at the same time, since different samples can use different adaptors.
* * Step 5: PCR amplify. Only the fragments with sequencing adaptors are amplified: they are enriched.
* * Step 6: Quality control: verify library concentration and verify library fragment lengths.
2. Data processing
* * **Filter** out garbage reads
* * **Alignment**: align the high quality reads to a genome 
* * **Count the read per gene**: to get read count matrix (row: genes, column: samples)
* * *  **Bulk RNA-seq**: a 'sample' is the average of a pool of cells (usually 6 million cells), might have 3 normal and 3 disease samples, or 6 total. 
* * * **single-cell RNA-seq**: treat each cell like an individual sample, so it can generate a lot of samples. There are usually 6 (bulk RNA-seq) to 800+ (single-cell RNA-seq) samples.
* * **Normalize the matrix**
* * **Further analysis**: Plot(PCA, Clustering), then Differential Gene Expression Analysis (edgeR or DESeq2)
* * **Conclusion/Observation**: 
* * * Close-research: If you know what you are looking for, you can see if the experiment validated your hypothesis
* * * Open-research: If you don't know what you are looking for, you can see if certain pathways are enriched in either the normal or mutant gene sets.

### single-cell RNA-seq 10X

### **ATAC-seq**: bulk ATAC-seq and single-cell ATAC-seq
1. scATAC-seq: provides insights on how the cell differentiation is controlled by key regulatory factors.
2. Applications: Simultaneously [study **open chromatin**, **nucleosome positioning**, and **transcription factor **occupancy](https://www.activemotif.com/blog-atac-seq)
* Regulation of gene expression
* Biomarker discovery
* Cellular response to treatment
* Validation of scRNA-seq
* Cellular heterogeneity
3. one of the **main advantages of ATAC-Seq** over other methods which analyze accessible chromatin regions or nucleosome positioning, like DNase-Seq or FAIRE-Seq, is that ATAC-Seq can be performed with significantly fewer cells (~ 50,000 cells for ATAC-Seq compared to millions of cells for the other methods).
4. 
![Protocol](http://education.knoweng.org/sequenceng/img/ATAC-seq.jpeg)

![Protocol](https://www.activemotif.com/uploads/images/web_site/services-hp-dec2015/open-chromatin.png)

5. **Single-Cell ATAC-Seq (scATAC-Seq)**: [A major limitation of all methods that use populations of millions of cells is that the data they produce is always an average of what’s happening in each of the individual cells in the population, which averages out the cell-to-cell variability that might be present in the sample and therefore might eliminate the ability to make observations about interesting phenomena in sub-populations. This variability is often an important feature of biology when it comes to things like tumor heterogeneity or developmental processes. Jason Buenrostro and colleagues, the original inventors of the ATAC-Seq method, set out to improve ATAC-Seq by adapting the ATAC-Seq protocol to make it compatible with single-cell analyses, which they published in the journal Nature.](https://www.activemotif.com/blog-atac-seq). This approach **(scATAC-Seq) improves ATAC-Seq in a way that enables researchers to study the biological variation in many sample types at the single-cell level, which will lead to a greater understanding of the molecular foundation of cellular heterogeneity.**

6. **Motivation of ATAC-seq**: [Methods like chromatin immunoprecipitation and reduced representation bisulfite sequencing have made it easier for researchers to investigate epigenetic modifications on a genome-wide scale. However, one of the potential limitations of these methods is that you need to already have an idea about what epigenetic mechanisms are at play in your experimental system. The ATAC-Seq method addresses this issue by giving researchers information about chromatin accessibility across the genome, regardless of the mechanism responsible. **Many researchers have started using ATAC-Seq as a first-pass screening approach to identify changes in chromatin accessibility between samples, and then they can focus their follow-up experiments (e.g, RNA-seq, RRBS and ChIP-seq) based on the results.** Whether you want to analyze the state of the chromatin in your sample or compare the chromatin state before and after a special treatment, **ATAC-Seq allows you to investigate genome-wide chromatin changes and can offer guidelines about which epigenetic modification or transcription factor should be studied next in the follow-up experiments and which method should be used to study them.**](https://www.activemotif.com/blog-atac-seq)

### RNA-seq analysis
1. PCA, Heatmap, Hierarchical Clustering, K-mean clustering, P-values, 
2. False Discovery Rate
3. Differential Gene expression
4. Linear Models
5. Machine learning
6. Deep learning
7. Emerging new analysis techniques

### Chip-seq: **Chip-Seq identifies the locations in the genome bound by proteins** (transcription factor: TF)
0. [StatQuest: A gentle introduction to ChIP-Seq](https://www.youtube.com/watch?v=nkWGmaYRues)
1. Input control: DNA purified from cells that are cross-linked, fragmented, but without adding any antibody for enrichment.
2. Input library control v.s wild-type control: https://www.biostars.org/p/290085/
* Input control (or Input library control): is w/o IP step.
* wild-type control: w/o antibody in IP step, no very useful these days.
* TF: **Transcription factors (TFs)** are proteins that bind to DNA and are capable of regulating the transcription of genes. TFs can be activators, which activate transcription of the genes they regulate, or repressors, which block the transcription of the genes they regulate.
4. [ChIP-seq protocol](http://education.knoweng.org/sequenceng/) and [data analysis pipeline](http://education.knoweng.org/sequenceng/)

### ![Nucleosome vs histone](https://ib.bioninja.com.au/_Media/nucleosome-diagram_med.jpeg)
### ![Nucleosome](https://qph.fs.quoracdn.net/main-qimg-489583a9af065c6779b0eb9aeda3a5d6)
### ![Nuclesome 2](https://ib.bioninja.com.au/_Media/organisation-of-dna_med.jpeg)
**Organisation of Eukaryotic DNA**
* The DNA is complexed with eight histone proteins (an octamer) to form a complex called a nucleosome
* Nucleosomes are linked by an additional histone protein (H1 histone) to form a string of chromatosomes
* These then coil to form a solenoid structure (~6 chromatosomes per turn) which is condensed to form a 30 nm fibre
* These fibres then form loops, which are compressed and folded around a protein scaffold to form chromatin
* Chromatin will then supercoil during cell division to form chromosomes that are visible (when stained) under microscope

### Interesting website:
1. Biostars: https://www.biostars.org/t/ChIP-Seq/
2. KnowEnG: education.knoweng.org/sequencing/
