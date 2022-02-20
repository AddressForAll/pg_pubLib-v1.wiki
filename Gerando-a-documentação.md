
```sql
-- 00 general
SELECT '<tr><td> <b><code>'||name||'(</code></b><i>'|| array_to_string(arguments_simplified,', ')||'</i><b><code>)</code> → </b> <i>'||return_type||'</i> <p>'|| comment||'</p>  </td></tr>' as html_doc 
FROM show_UDF_simple('public','^(iif|round|round|minutes|trunc_bin)$');

-- 01 array
SELECT '<tr><td> <b><code>'||name||'(</code></b><i>'|| array_to_string(arguments_simplified,', ')||'</i><b><code>)</code> → </b> <i>'||return_type||'</i> <p>'|| comment||'</p>  </td></tr>' as html_doc 
FROM show_UDF_simple('public','^(pg_csv_head|pg_csv_head_tojsonb|jsonb_to_bigints|jsonb_to_bigints|unnest_2d_1d|array_.+)$');

-- 01 python-string
SELECT '<tr><td> <b><code>'||name||'(</code></b><i>'|| array_to_string(arguments_simplified,', ')||'</i><b><code>)</code> → </b> <i>'||return_type||'</i> <p>'|| comment||'</p>  </td></tr>' as html_doc 
FROM show_UDF_simple('public','^(py3_return_version|str_to_normalized_unicode|yaml_to_jsonb|jsonb_to_yaml|file_exists|jsonb_mustache_render|yamlfile_to_jsonb)$');

-- 02 string
SELECT '<tr><td> <b><code>'||name||'(</code></b><i>'|| array_to_string(arguments_simplified,', ')||'</i><b><code>)</code> → </b> <i>'||return_type||'</i> <p>'|| comment||'</p>  </td></tr>' as html_doc 
FROM show_UDF_simple('public','^(to_bigint|to_integer|to_hex|stragg_prefix|str_urldecode|str_abbrev.+)$');

-- 03-admin
...
```
<table>
<tr><td> Function<p>Description<br>Example</p></td></tr>

 <tr><td> <b><code>iif(</code></b><i>boolean, anyelement, anyelement</i><b><code>)</code> → </b> <i>anyelement</i> <p>Immediate IF. Sintax sugar for the most frequent CASE-WHEN. Avoid with text, need explicit cast.</p>  </td></tr>
 <tr><td> <b><code>round(</code></b><i>double precision, integer</i><b><code>)</code> → </b> <i>numeric</i> <p>Cast for ROUND(float,x). Useful for SUM, AVG, etc. See also https://stackoverflow.com/a/20934099/287948.</p>  </td></tr>
 <tr><td> <b><code>round(</code></b><i>double precision, double precision</i><b><code>)</code> → </b> <i>float8</i> <p>ROUND by accuracy. See Round9 at https://stackoverflow.com/a/20933882/287948</p>  </td></tr>

 <tr><td> <b><code>jsonb_to_bigints(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>_int8</i> <p>Casts JSON array of non-floating numbers to SQL array of bigints.</p>  </td></tr>
 <tr><td> <b><code>pg_csv_head(</code></b><i>text, text, bigint</i><b><code>)</code> → </b> <i>_text</i> <p>Devolve array do header de um arquivo CSV com separador estrito, lendo apenas primeiros bytes.</p>  </td></tr>


</table>


