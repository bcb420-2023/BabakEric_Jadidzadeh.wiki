# Duration

Time estimated: 16 hours

Time taken: 18 hours

Date started: Apr. 4, 2023

Date completed: Apr. 8, 2023

# Preparation

* Read Week 10's notes including "Example of running GSEA from R" and while GSEA was not run within R for the assignment, it was helpful to get started with it and get an idea of the assignment requirements.

* The Cytoscape101 PDF was not very helpful for the assignment for me, and I already was familiar with Cytoscape.

# Assignment

## GSEA

I pretty much did the exact same thing as was done in the homework, which was nice because I knew what to do. 

When I saw that the downregulated genes from GSEA were only 69, I began doubting whether the na_neg results from GSEA were the downregulated genes at all. In contrast, the thresholded list of downregulated genes were 4646. But then I realized that what isn't upregulated should for the most part be downregulated. 5107 / 5176 total genes from GSEA na_pos leaves 5176 - 5107 = 69. So why is the thresholded list bigger? The total number of genes in the ranked list is 13279, and 12919 were able to be processed in GSEA. My doubts were cleared about whether the na_neg results were downregulated genes when I used the Enrichment Map app in Cytoscape. I think that the difference in the methods used to calculate thresholded and non-thresholded lists is why the values are different, but I am still not sure about that.

## Cytoscape

I was looking forward to this part of the assignment because of my familiarity with Cytoscape and an eagerness to learn it better. The apps were interesting and helpful to use for data analysis. There a bug becomes discovered in GSEA that makes the NES values null, so the NES (GSEA only) setting had to be set to positive because the negative had the null values. The AutoAnnotate app was nice because the clustering made it possible to see the functional relations between gene sets. I was quite pleased to see that there was a pathway evident of the chosen paper.

# References

Isserlin, R. 2020-07-24. Enrichment Map Analysis Pipeline.