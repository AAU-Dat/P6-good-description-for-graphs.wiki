# RDF Schema 
is a general-purpose language for representing simple RDF vocabularies on the Web.

RDF Schema (Resource Description Framework Schema) is a language used to describe the structure of RDF (Resource Description Framework) data. It provides a way to define classes, properties, and relationships between them, and helps to make the meaning of the data clearer and more explicit.

Here are some simple examples to illustrate RDF Schema concepts:

1.
Defining a Class A class is a grouping of resources that share some common characteristics. To define a class in RDF Schema, we use the "rdfs:Class" property. For example:     
``` php
<rdfs:Class rdf:about="http://example.com/Person">
  <rdfs:label>Person</rdfs:label>
  <rdfs:comment>A human being</rdfs:comment>
</rdfs:Class>
```
This example defines a class called "Person" with a label and comment.


2.
Defining a Property A property is an attribute or characteristic of a resource. To define a property in RDF Schema, we use the "rdf:Property" property. For example:


```php
<rdf:Property rdf:about="http://example.com/hasAge">
  <rdfs:label>has age</rdfs:label>
  <rdfs:comment>The age of a person</rdfs:comment>
  <rdfs:domain rdf:resource="http://example.com/Person"/>
  <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#integer"/>
</rdf:Property>
```

This example defines a property called "hasAge" that has a label, comment, domain (which is the class that the property is applicable to), and range (which is the data type of the property value).