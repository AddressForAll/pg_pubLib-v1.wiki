
```sql
-- 00 general
SELECT schema_name, name, arguments_simplified, comment 
FROM show_UDF_simple('public','^(iif|round|round|minutes|trunc_bin)$');

-- 01 array
SELECT schema_name, name, arguments_simplified, comment 
FROM show_UDF_simple('public','^(pg_csv_head|pg_csv_head_tojsonb|jsonb_to_bigints|jsonb_to_bigints|unnest_2d_1d|array_.+)$');

-- 01 python-string
SELECT schema_name, name, arguments_simplified, comment 
FROM show_UDF_simple('public','^(py3_return_version|str_to_normalized_unicode|yaml_to_jsonb|jsonb_to_yaml|file_exists|jsonb_mustache_render|yamlfile_to_jsonb)$');

-- 02 string
SELECT schema_name, name, arguments_simplified, comment 
FROM show_UDF_simple('public','^(to_bigint|to_integer|to_hex|stragg_prefix|str_urldecode|str_abbrev.+)$');

-- 03-admin
...
```