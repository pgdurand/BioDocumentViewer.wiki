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

To understand how to implement such services, you can have a look at the services already available in BDV:

* [NCBI Service](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ncbi): provide access to the remote Entrez data banks;
* [EBI Service](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ebi): provide an access to the remote EBI-Eye data banks;
* [Ensembl Service](https://github.com/pgdurand/BioDocumentViewer/tree/master/src/bzh/plealog/bioinfo/docviewer/service/ensembl): provide an access to Ensembl.

NCBI and EBI Services provide sequence data. Ensembl Service provides access to Variants data.