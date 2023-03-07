## G:Profiler homework assignment

For this assignment, ambiguous gene queries were ignored.

### What is the top term returned in each data source?

GO biological process: immune system process
Reactome: Immune system
WikiPathways: TYROBP causal network in microglia (with ambiguous gene queries ignored), Allograft rejection (most annotations for ambiguous gene queries selected)

### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO biological process: 2683 (total)
Reactome: 2041 (total)
WikiPathways: 60 (total)

### How many genes from our query are found in the above genesets?

GO biological process: 287 (total intersect query)
Reactome: 217 (total intersect query)
WikiPathways: 27 (total intersect query)

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes, we now have antigen processing and presentation (GO:BP), Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (REAC), but the same result for WP as the the top term returned in each data source.

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Immunoreactive because the results are immunology-related.

### Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

No, it's found only in the GO biological process results and not the biological pathways. The associated terms are: response to stimulus, response to stress, cellular response to stimulus, and positive regulation of biological process.
