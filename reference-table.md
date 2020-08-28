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
* **content_id** unique ID of the category
* **parent_id**  content_id of the parent category (0 for top-level)
* **index_scan** bit mask
> 63..0 bits: reserved
* _json_data_ (json attributes)
> `"name"` category name (e.g. "Computers")  
> `"desc"` category description  
> `"filters"` array of filter IDs (entity_id = 12)


### filter names (entity_id = 12)
* _content_id_ unique ID of the filter name (starting with 100,000), e.g. "Brand", "Weight"
* _parent_id_  0
* _index_scan_ bit mask
> 63..0 bits: reserved
* _json_data_ (json attributes)
> `"name"` filter name  
> `"desc"` filter description  
> `"type"` 1 = checkbox, 2 = radio button, 11 = min-max price
  

### filter values (entity_id = 100000 .. 999999)
* _entity_id_ content_id of the filter name (entity_id = 12)
* _content_id_ sequential ID of the filter value
* _parent_id_ = 0
* _index_scan_ bit mask
> 63..0 bits: reserved
* _json_data_ (json attributes)
> `"name"` filter value   (e.g. "100 - 200 g", "200 - 500 g")  
> `"desc"` filter description   
