## Evaluate your results Let 2 persons assess the relevancy of the top 10 documents for 5 different queries. Compute Cohen's kappa. Determine the average precision at 10 for your system based on these 5 queries, and the two relevance assesments. Also plot the P@10 (for both judges) for each query, showing differences in hard and easy queries.

Cohen's kappa:
K = (po-pe)/(1-pe)
p(o) = 46/50
p(yes) = (34/50) * (30/50) = 0.408
p(no) = (16/50) * (20/50) = 0.128
pe = 0.408 + 0.128 = 0.536
K = 0.384/0.464 = 0.8275

So the cohen's kappa of the two judges is 0.83  