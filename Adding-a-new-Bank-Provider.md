**Documentation in progress...**

## DevDoc

This document is intended fo the following audience: _developers_.

## Introduction

BioDocumentProvider was originally designed to query and get sequence information from public web services: [NCBI Entrez eUtils services](https://www.ncbi.nlm.nih.gov/books/NBK25499/) (NCBI, Bethesda, USA) and [EB-eye Search services](https://www.ebi.ac.uk/ebisearch/) (EBI, Hinxton, UK).

However, the software uses the Model-View-Controller (MVC) paradigm as well as a simple plugin architecture to enable the addition of new services, even ones that do not serve sequence data. 

## Software architecture

To achieve its business work, BioDocumentProvider (BDV) connects to these web services using what we call a [[BankProvider|https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/BankProvider.java]].

In turn, a BankProvider defines the list of available bank(s) for that service. Each such bank is a [BankType](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/BankType.java). And this BankType is responsible for providing the MVC implementation:

* a [QueryModel](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/QueryModel.java): it defines the fields that are available for query from the remote server;
* a [QueryEngine](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/QueryEngine.java): it defines the controller, i.e. the entity responsible for managing transactions with the remote server. This entity is cloasely associated to a [ServerConfiguration](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/ServerConfiguration.java);
* a [Search](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/Search.java) and a [Summary](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/Summary.java): the data models handled by BDV to present query results to the user. These two data models are augmented by the presentation layer, called [SummaryDocPresentationModel](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/SummaryDocPresentationModel.java).

Now, all these entities are Java interfaces you have to implement to setup a new data bank provider for BDV.

##Real services

To understand how to implement such services, you can have a look at those already available in BDV to query and retrieve sequence data from NCBI, EBI and Ensembl.

BDV was originally designed to handle [NCBI Entrez databanks system](https://www.ncbi.nlm.nih.gov/books/NBK3837/) (NCBI, Bethesda, USA) and more precisely to query, retrieve and display sequence information out of nucleotide and protein banks.

Then, it was augmented yo use [EBI-Search databanks system](https://www.ebi.ac.uk/ebisearch/) (EBI, Hinxton, UK), again to deal with sequence information.

Finally, more recently I have added an [Ensembl Service](http://www.ensembl.org/info/docs/api/variation/index.html) to deal with a different type of data: variations. A way to show that BDV is opened to manage different data flavours related to sequences.

Those three services are contained in an appropriate package, as follows: 

* [NCBI Service](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi)
* [EBI Service](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ebi)
* [Ensembl Service](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ensembl)

##How to create a new service?

To illustrate how to add a new BankProvider service, let's take the example of the NCBI one. Which is actually the one for which BDV was originally designed for.

###Step 1 - analyze the remote API

Considering NCBI databanks access, one can use the [NCBI Entrez eUtils services](https://www.ncbi.nlm.nih.gov/books/NBK25499/). This is a URL-based API relying upon the use of several sevices among which:

* [ESearch](https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.ESearch): to query NCBI given some terms such as sequence ID, gene names, publication date, organism, etc.
* [ESummary](https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.ESummary): from ESearch, you get a set of sequence IDs you can use with ESummary for retrieve short descriptions of these sequences.
* [EFetch](https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.EFetch): to query NCBI with a sequence ID and retrieve the full entry.

Now, of course NCBI remote services will serve BDV with some data we have to deal with.

###Step 2 - prepare data models

Playing with the three NCBI services above mentioned led us to the design of the data model ready to be used by BDV. This data model is made of concrete implementations of [Search](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/Search.java) and [Summary](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/Summary.java) interfaces. They are served by these two classes:

* [EntrezSearchLoader](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi/model/EntrezSearchLoader.java): handles NCBI XML data served by ESearch service and creates BDV [Search](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/Search.java) instances
* [EntrezSummaryLoader](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi/model/EntrezSummaryLoader.java): handles NCBI XML data served by ESummary service and creates BDV [Summary](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/Summary.java) instances

During the preparation of these classes, we had to deal with official [NCBI DTDs](https://www.ncbi.nlm.nih.gov/dtd/): esearch.dtd and esummary-v1.dtd. They were used to automatically generate Java/XML binding classes using JAXB framework, part of the official Oracle's Java SDK. DTDs are located [here](https://github.com/pgdurand/BioDocumentViewer/tree/master/schema) and generated classes are in packages [bzh.plealog.bioinfo.docviewer.service.ncbi.model.esearch](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi/model/esearch) and [bzh.plealog.bioinfo.docviewer.service.ncbi.model.esummary](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi/model/esummary).

###Step 3 - setup the query engine

The QueryEngine is the component used by BDV to handle connections to the remote service. Here, we target NCBI, so we setup these classes:

* [EntrezServerConfiguration](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi/io/EntrezServerConfiguration.java): contains the URL templates to use by BDV to query NCBI services;
* [EntrezQueryEngine](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi/io/EntrezQueryEngine.java): contains the controller enabling BDV to connect to NCBI.


 