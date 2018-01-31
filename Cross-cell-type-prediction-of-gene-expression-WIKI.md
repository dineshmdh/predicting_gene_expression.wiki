Here we explain the idea behind the modeling framework, comparison against current state-of-the-art, and some drawbacks of the model. 

## Idea behind Neural Network based modeling framework
Being a cross-cell type supervised model, training, validation and testing the gene-regulation neural net model is done using a disjoint subset of cell types that are grouped by their lineage. We use neural networks to model non-linear, synergistic and potentially hierarchical regulatory relationships between regulatory chromatin sites and TFs. For every gene, ENCODE enhancers near its TSS and a set of predicted regulatory TFs (Transcription Factors) obtained from [CellNet](https://www.ncbi.nlm.nih.gov/pubmed/25126793) are used as features. 

![Pipeline and Modeling Framework](https://github.com/dineshmdh/predicting_gene_expression/blob/master/Images/methods_protocol_and_NNframework.png "Modeling framework")

**Figure A** above shows the data processing steps. Please see [this repository](https://github.com/dineshmdh/pool_gene_infos) for details on how the Epigenomics Roadmaps (which includes 14 ENCODE samples) were processed. **Figure B** shows the simple neural network modeling framework. Note that we allow at most two hidden layers - the number of hidden layers and hidden units in each hidden layer is chosen using TPE algorithm implementation in [hyperopt](https://github.com/hyperopt/hyperopt).


## Comparison against JEME model
To our knowledge, this is the first cross-cell type prediction framework that also makes use of the expression level of regulatory TFs in the test cell type(s). Previously, cross-cell type gene expression prediction models have been developed, the best-to-date being the [JEME](https://www.nature.com/articles/ng.3950) (short for Joint Effect of Multiple Enhancers) model published in 2017. A major limitation of JEME is that it requires larger array of datasets and features – namely, three different histone markers for enhancers (H3K4me1, H3K27ac, H3K27me3) in addition to the DNase-seq data across all cis-enhancers, promoter and regions in between. Our model comparatively, just requires chromatin accessibility (like DNase-seq) and transcriptional expression (like RNA-seq) data. Our result shows that biological prediction with two important regulatory factors - namely, cis-regulatory elements, and regulatory TFs - can yield similar performance as those that make use of large collection of (potentially just correlative) histone modification features (see Figure below). 

![Preliminary test results on 261 genes](https://github.com/dineshmdh/predicting_gene_expression/blob/master/Images/res_med_test_error.png "Test results on 261 genes")

The overlapping density plot above is an aggregate plot for all such median test percentage errors for a small subset of genes. (These genes are obtained from [this paper](https://academic.oup.com/nar/article/45/20/11684/4107215 "MyoD paper") that are collectively either reprogrammed or non-reprogrammed during a myogenic transdifferentiation study.) Our median test percentage error across all of these test groups is just 8.1 +/- 6.7%. The median test percentage error reported with JEME is shown with the red dashed line (see [JEME](https://www.nature.com/articles/ng.3950), Supplemental Figure 6). 


## Some drawbacks of the model
1. One major limitation of the model is that the list of regulatory TFs predicted to regulate the gene of interest is not complete. The TF-TG (i.e. TF-Target Gene) list is obtained from CellNet has low recall, meaning the number of false negatives is high. A higher quality human TF-TG network would therefore help improve the model performance. 
2. Another limitation is that we inherently do not consider other modes of gene regulation, such as 3-D enhancer loops, micro-RNA and eQTL based regulation. Despite this, our model seems to perform well, indicating that the the regulation of many genes can be predicted efficiently without data on "higher order" modes of regulation. 
3. By design of our leave-one-tissue-group-out learning framework, our model does not perform well for tissue-specific genes tested against the same tissues. 
