You may access your collection's data through Resource Map's IHE CSD API endpoint. 

### Specs 

http://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_Suppl_CSD_Rev1%201_TI_2013-09-20.pdf

### Example

We've set up an example of a CSD ready collection at [http://resourcemap.instedd.org/en/collections?collection_id=1071](http://resourcemap.instedd.org). 

We made it public so you can follow this doc even if you still haven't signed up to Resource Map. We based most of the examples you'll see below on this collection.

### CSD Actor

When it comes to CSD, Resource Map plays the role of a Care Services Directory (see "35.1 CSD Actors, Transactions, and Content Modules" in the specs). 

A CSD Care Services Directory actor has only one responsibility: given a timestamp, it returns all the entities that have been created, modified or deleted since that moment (see "3.74.4.1 Query for Updated Services Request" in the specs). 

There are four different kinds of entities that a Care Services Directory may provide: organizations, providers, facilities and services. In particular, given Resource Map works as an [OHIE Facility Registry](http://ohie.org/architecture/), it only provides facilities.

### Endpoint

For a comprehensive description of how you should query a Care Services Directory see "3.74.4.1.2 Message Semantics" in the specs). As you can find there, in order to query a directory you're supposed to POST a SOAP message to a known URI. 

In Resource Map, the URI depends on the collection you intend to query. For instance, our CSD Sample collection has id=1071 which results in the following Care Services Directory endpoint URI:

[http://resourcemap.instedd.org/plugin/csd_api/collections/1071/csd_api/get_directory_modifications](http://resourcemap.instedd.org/plugin/csd_api/collections/1071/csd_api/get_directory_modifications)


