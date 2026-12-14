# Network Metrics Analysis of LLM Posts

## Metrics Summary
The network was built by connecting **keywords** that appear together in the same posts.

*   **Average Degree:** 6.33
    *   *Interpretation:* On average, each keyword co-occurs with ~6 other distinct keywords, which indicates a highly interconnected set of topics.
*   **Average Strength:** 62.56
    *   *Interpretation:* Strength is the total co-occurrence frequency. A high value suggests that keywords not only connect to several topics, but do so very frequently.
*   **Global Clustering Coefficient:** 0.7016
    *   *Interpretation:* A value of 0.7 is extremely high (the maximum is 1.0). If keyword A appears with B, and B with C, A is very likely to appear with C. Topics form tightly knit semantic groups ("cliques").

## Top Co-occurrences
The strongest connections (topic pairs that most often appear together) are:

| Keyword 1 | Keyword 2 | Frequency (Weight) |
|-----------|-----------|--------------------|
| emissions | renewable energy | 64 |
| green transition | renewable energy | 47 |
| emissions | global warming | 43 |
| greenhouse effect | global warming | 31 |
| green transition | emissions | 26 |

In short, the discourse revolves around the **green transition** and **renewable energy** as a response to **emissions** and **global warming**.

## Visualization: Circular Graph
The co-occurrence graph in a circular layout. Edge thickness represents connection strength (co-occurrence count).

![Circular keyword graph](jupyter/analysis_results/LLM_posts/circular_graph.png)
