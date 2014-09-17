You may access your collection's data through Resource Map's IHE CSD API endpoint. 

### Reference 

http://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_Suppl_CSD_Rev1%201_TI_2013-09-20.pdf

### Example

We've set up an example of a CSD ready collection at [http://resourcemap.instedd.org/en/collections?collection_id=1071](http://resourcemap.instedd.org). 

We made it public so you can follow this doc even if you still haven't signed up for Resource Map user yet. We based most of the examples you'll see below on this collection.

### CSD Actor

When it comes to CSD, Resource Map plays the role of a Care Services Directory (see "35.1 CSD Actors, Transactions, and Content Modules" in the reference). 

A CSD Care Services Directory actor has only one responsibility: given a timestamp, it returns all the entities that have been created, modified or deleted since that moment. 

There are four different kinds of entities that a Care Services Directory may provide: organizations, providers, facilities and services. In particular, since Resource Map works as an [OHIE Facility Registry](http://ohie.org/architecture/), it only provides facilities.