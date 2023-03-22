VoID (Vocabulary of Interlinked Datasets) is a metadata vocabulary for describing RDF (Resource Description Framework) datasets. It provides a way to describe the structure and content of a dataset, including information about the data sources, the classes and properties used in the dataset, and the size and format of the data.

Here are some simple examples to illustrate VoID concepts using plain text:

Dataset Description To describe a dataset using VoID, we use the "void:Dataset" class. For example: 
```php
@prefix void: <http://rdfs.org/ns/void#> .

<http://example.com/dataset> a void:Dataset ;
  void:title "Example Dataset" ;
  void:description "A sample dataset for illustration purposes" ;
  void:uriSpace "http://example.com/" ;
  void:subset <http://example.com/dataset/subset> ;
  void:triples 1000 .

```
