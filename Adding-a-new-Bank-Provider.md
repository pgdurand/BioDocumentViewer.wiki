**Documentation in progress...**

## DevDoc

This document is intended fo the following audience: _developers_.

## Introduction

BioDocumentProvider was originally designed to query and get sequence information from public web services: [NCBI Entrez eUtils services](https://www.ncbi.nlm.nih.gov/books/NBK25499/) (NCBI, Bethesda, USA) and [EB-eye Search services](https://www.ebi.ac.uk/ebisearch/) (EBI, Hinxton, UK).

However, the software uses the Model-View-Controller (MVC) paradigm as well as a simple plugin architecture to enable the addition of new services, even ones that do not serve sequence data. 

## Software architecture

To achieve its business work, BioDocumentProvider connects to these web services using what we call a [[BankProvider|https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/BankProvider.java]].

In turn, a BankProvider will define the list of available bank(s) for that service. Each such bank is a [BankType](https://github.com/pgdurand/BioDocumentViewer/blob/master/src/bzh/plealog/bioinfo/docviewer/api/BankType.java).

