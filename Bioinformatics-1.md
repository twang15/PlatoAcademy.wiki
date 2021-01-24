### RNA sequencing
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

### RNA-seq analysis
1. PCA, Heatmap, Hierarchical Clustering, K-mean clustering, P-values, 
2. False Discovery Rate
3. Differential Gene expression
4. Linear Models
5. Machine learning
6. Deep learning
7. Emerging new analysis techniques

### Chip-seq
0. [StatQuest: A gentle introduction to ChIP-Seq](https://www.youtube.com/watch?v=nkWGmaYRues)
1. Input control: DNA purified from cells that are cross-linked, fragmented, but without adding any antibody for enrichment.
2. Input library control v.s wild-type control: https://www.biostars.org/p/290085/
* Input control (or Input library control): is w/o IP step.
* wild-type control: w/o antibody in IP step, no very useful these days.
3. **Chip-Seq identifies the locations in the genome bound by proteins** (transcription factor: TF)
* TF: **Transcription factors (TFs)** are proteins that bind to DNA and are capable of regulating the transcription of genes. TFs can be activators, which activate transcription of the genes they regulate, or repressors, which block the transcription of the genes they regulate.
4. [ChIP-seq protocol](http://education.knoweng.org/sequenceng/) and [data analysis pipeline](http://education.knoweng.org/sequenceng/)



### Interesting website:
1. Biostars: https://www.biostars.org/t/ChIP-Seq/
2. KnowEnG: education.knoweng.org/sequencing/
