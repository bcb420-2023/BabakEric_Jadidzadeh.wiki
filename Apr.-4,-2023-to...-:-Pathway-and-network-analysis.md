# Duration

Time estimated: 16 hours

Time taken:



When I saw that the downregulated genes from GSEA were only 69, I began doubting whether the na_neg results from GSEA were the downregulated genes at all. In contrast, the thresholded list of downregulated genes were 4646. But then I realized that what isn't upregulated should for the most part be downregulated. 5107 / 5176 total genes from GSEA na_pos leaves 5176 - 5107 = 69. So why is the thresholded list bigger? The total number of genes in the ranked list is 13279, and 12919 were able to be processed in GSEA.