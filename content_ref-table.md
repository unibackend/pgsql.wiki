### Structure:
* entity_id (integer, NOT NULL)
* content_id (integer, NOT NULL)
* parent_id  (integer, NOT NULL)
* index_scan (bigint)
* jdesc (jsonb)

### Primary key:

* content_ref_pkey (entity_id, content_id) INCLUDE(parent_id, index_scan)

### Indexes:

* BTREE content_ref_parent_index (entity_id, parent_id) INCLUDE(content_id, index_scan)

## List of entities

### categories (entity_id = 1)
* content_id: unique ID of the category
* parent_id:  content_id of the parent category (0 for top-level)
* index_scan bit mask
> 63..0 bits: reserved
* jdesc (json attributes)
> "name": "<category name>"
>
> "desc": "<category description>"


### filter types (entity_id = 2)


### categories (entity_id = 2)


> 1  category
> 2  filter types
> 100000 .. 999999  filter values for each filter type as specified in "content_id" for entity_id = 2

### content_id


### parent_id


### index_scan 


### jdesc 