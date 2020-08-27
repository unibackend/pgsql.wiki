### Structure:
* entity_id (integer, NOT NULL)
* content_id (integer, NOT NULL)
* parent_id  (integer, NOT NULL)
* index_scan (bigint)
* json_data jsonb)

### Primary key:

* reference_pkey (entity_id, content_id) INCLUDE(parent_id, index_scan)

### Indexes:

* BTREE reference_parent_index (entity_id, parent_id) INCLUDE(content_id, index_scan)

## List of entities

### categories (entity_id = 11)
* content_id: unique ID of the category
* parent_id:  content_id of the parent category (0 for top-level)
* index_scan bit mask
> 63..0 bits: reserved
* json_data (json attributes)
> `"name"` category name  
> `"desc"` category description  

### filter types (entity_id = 12)
* content_id: unique ID of the filter type
* parent_id:  content_id of the parent category (0 for top-level)
* index_scan bit mask
> 63..0 bits: reserved
* json_data (json attributes)
> `"name"` category name  
> `"desc"` category description  

### filter values (entity_id = 100000 .. 999999)
* entity_id: content_id of the filter type (entity_id = 12)


