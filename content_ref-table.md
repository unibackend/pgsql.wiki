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

### entity_id
* 1  category
* 2  filter types
* 100000 .. 999999  filter values for each filter type as specified in "content_id" for entity_id = 2

