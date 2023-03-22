### Questions

1. Explain the reasons for using each of the above parameters.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

   1. What is its pvalue, ES, NES and FDR associated with it.
   2. How many genes in its leading edge?
   3. What is the top gene associated with this geneset?

### Answers

1. * mesenchymal vs immuno rank file

     The ranked list of genes is inputted into GSEAPreranked for processing.

   * genesets from the baderlab geneset collection

     The gene sets identify genes using the same feature identifiers as those used in the ranked list.

   * maximum geneset size of 200

     Limiting the size to 200 makes it so the results are filtered from too large of a geneset that would tax resources and make complicated data.

   * minimum geneset size of 15

     A minimum size so that there is enough data to use to return.

   * gene set permutation

     The number of times the data is "shuffled" and is for preranked gene lists.

2. **Mesenchymal**

   Top GeneSet: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

   p-value: 0.0

   ES: 0.86580086

   NES: 2.5585685

   FDR: 0.0

   Number of genes in its leading edge: about 85

   Top gene associated with this geneset: FBN1

   <br />

   **Immunoreactive**

   Top GeneSet: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE

   p-value: 0.0

   ES: -0.8560622

   NES: -2.901677

   FDR: 0.0

   Number of genes in its leading edge: about 50

   Top gene associated with this geneset: PROCR

### References

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. [https://doi.org/10.1073/pnas.0506580102](https://doi.org/10.1073/pnas.0506580102)