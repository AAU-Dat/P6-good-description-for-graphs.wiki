## Already made solutions

### FedX
"FedX propose novel join processing and grouping techniques to minimize the number of remote requests, and develop an effective solution for source selection in the absence of preprocessed metadata."
This means that FedX is a query processing system for federated RDF data. It works on SPARQL queries. It works as follows: FedX looks after triple patterns, if a pattern matches with another triple pattern by a federation, a federation is like a head for the triple, that explains what it is. It then takes the triple patterns and looks for the best source to get. 

### sources
https://link.springer.com/chapter/10.1007/978-3-642-25073-6_38

### Lusail
Lusail is a query processing system for federated RDF data. Lusail uses a novel query rewriting algorithm to push computation to the local endpoints by relying on information about the RDF instances and not only the schema. The query rewriting algorithm has the additional advantage of exposing parallelism in query processing, which Lusail exploits through advanced scheduling at query run time. It works on SPARQL queries. %all taken from the paper abstract as a quote.

### sources
https://dl.acm.org/doi/abs/10.1145/3164135.3164144

### Fed-DSATUR
Fed-DSATUR is a distributed algorithm for the graph coloring problem. It is based on the DSATUR algorithm, which is a heuristic for the graph coloring problem. It works on RDF graphs. What the DSATUR algorithm does is to assign a color to a vertex in a graph, such that no two adjacent vertices have the same color. The DSATUR algorithm is a greedy algorithm, which means that it makes the best choice at each step. It workson SPARQL queries. 

### sources
https://link.springer.com/chapter/10.1007/978-3-662-49534-6_4

### HiBISCuS
HiBISCuS is a system that helps optimize SPARQL queries in a federation of multiple SPARQL endpoints. The system works by decomposing the original SPARQL query into smaller subqueries, which can be executed in parallel on different endpoints. This can significantly speed up the overall execution time of the query.

HiBISCuS uses a technique called query graph rewriting to decompose the original query. This technique involves creating a query graph that represents the structure of the original query, and then breaking it down into smaller subgraphs that can be executed independently.

The system then uses a cost-based approach to determine the best order in which to execute the subqueries, based on factors such as data transfer costs and estimated execution times. The system also takes into account the completeness of the answers retrieved from each endpoint, to ensure that the overall answer is as complete as possible.

### sources
https://link.springer.com/chapter/10.1007/978-3-319-07443-6_13

### CostFed
It is basically the same as HiBISCuS, it is just cost-based this time, still works on SPARQL queries.

### sources
https://www.sciencedirect.com/science/article/pii/S1877050918316211

### ANAPSID
ANAPSID is a system that helps optimize SPARQL queries in a federation of multiple SPARQL endpoints. It focuses on not making deadlocks and integrates concurrency to the queries. 

### sources
https://link.springer.com/chapter/10.1007/978-3-642-25073-6_2

### ADERIS
ADERIS requires specific information of the data in the database, basically HiBISCuS but with more information. Works on SPARQL queries.

### sources
https://link.springer.com/chapter/10.1007/978-3-642-25106-1_28

### Odessy
Makes the same decisions as the others, it just needs more information about the data. Works on SPARQL queries.

### sources
https://vbn.aau.dk/da/publications/the-odyssey-approach-for-optimizing-federated-sparql-queries

### VoID-Based Query Optimization
VoID (Vocabulary of Interlinked Datasets) is a vocabulary that provides a standard way of describing metadata about RDF datasets. VoID-based approaches refer to techniques that use VoID metadata to improve data discovery, integration, and querying across multiple RDF datasets.

One common VoID-based approach is to use VoID descriptions to perform dataset selection. Dataset selection involves identifying relevant datasets that contain the information needed to answer a particular query. VoID descriptions can provide important metadata about datasets, such as their size, coverage, and quality, which can help to determine which datasets are most relevant to a given query. By using VoID descriptions to guide dataset selection, it is possible to improve the efficiency and accuracy of RDF data integration and querying.

Another VoID-based approach is to use VoID descriptions to perform federated querying. Federated querying involves querying multiple datasets at the same time, and combining the results into a single answer set. VoID descriptions can provide important information about the structure and content of individual datasets, which can help to optimize the execution of federated queries. By using VoID descriptions to guide federated querying, it is possible to improve the efficiency and accuracy of RDF data integration and querying across multiple datasets.

In addition to dataset selection and federated querying, VoID-based approaches can also be used to improve data discovery and exploration. VoID descriptions can provide information about the relationships between different datasets, as well as the entities and properties that they contain. This information can be used to create visualizations and other tools that allow users to explore and navigate large RDF datasets more easily.

Overall, VoID-based approaches are an important tool for improving the efficiency and accuracy of RDF data integration and querying across multiple datasets. By using VoID metadata to guide dataset selection, federated querying, and data discovery, it is possible to create more powerful and effective RDF-based applications. 

### sources
https://www.w3.org/TR/void/


https://github.com/whanley/RDF-tutorial/blob/master/making-a-small-rdf-database.md