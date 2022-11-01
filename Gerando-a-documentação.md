Ver também  [test long documentation](https://github.com/AddressForAll/pg_pubLib-v1/wiki/test-long-documentation),  [`/docs`](https://github.com/AddressForAll/pg_pubLib-v1/tree/main/docs) e [digital-guard/preserv/issue 84](https://github.com/digital-guard/preserv/issues/84)... In 2022-10 at https://github.com/AddressForAll/pg_pubLib-v1/blob/main/src/pgdoc-step1-ini.sql

PS: ver schema `pg_catalog`  para as funções nativas.

## Principal
Um conjunto de filtros mais específicos é aplicado. O grep abaixo ajuda a obter as regular expressions.
```sh
grep -v COMMENT *.sql | grep FUNCTION 
# after all generation:
sudo chmod 766 /tmp/*.md
```

```sql
DELETE FROM pgdoc.selected_docs;

WITH pubf AS (
  SELECT * 
  FROM pgdoc.doc_UDF_show_simplelines_asXHTML('public','','^(ST_|_st_|geometry_|_postgis_)')
  WHERE j->>'language' IN ('sql', 'plpgsql', 'plpython3u') AND j->>'prokind' IN ('func', 'agg')
)
INSERT INTO pgdoc.selected_docs
    SELECT 'misc.md', 'general', *
    FROM pubf WHERE j->>'name' ~* '^(iIF|ROUND|trunc|decimal)'
  UNION ALL
    SELECT 'array.md', 'array', *
    FROM pubf WHERE j->>'name' ~* '^(pg_csv_head|array_last|jsonb_to_|array_|unnest_|bigint2d_|base36_|ROUND)'
  UNION ALL
    SELECT 'string.md', 'python', *
    FROM pubf WHERE j->>'name' ~* '^(py3_|str_to_normalized|yaml_to_jsonb|jsonb_to_yaml|file_exists|jsonb_mustache_render|yamlfile_to_jsonb|hcodes_common_prefix)'
  UNION ALL
    SELECT 'string.md', 'scalar', *
    FROM pubf WHERE j->>'name' ~* '^(to_bigint|to_integer|to_hex|stragg_prefix|str_abbrev_|str_urldecode|lexname_)'
  UNION ALL
    SELECT 'misc.md', 'admin', *
    FROM pubf WHERE j->>'name' ~* '^(pg_relation_lines|volat_file_write|pg_tablestruct_dump|jsonb_pg_stat|sql_parse_|doc_UDF_)'
  UNION ALL
    SELECT 'json.md', 'misc', *
    FROM pubf WHERE j->>'name' ~* '^(jsonb_objslice|jsonb_object_keys_as|jsonb_strip_nulls|jsonb_object_len|jsonb_rename|jsonb_summable|jsonb_pretty|csv_to_jsonb)'
  UNION ALL
    SELECT 'string.md', 'aggregate', *
    FROM pubf WHERE j->>'name' ~* '^(stragg_prefix)'
  UNION ALL
    SELECT 'hcode.md', 'Distrib', *
    FROM pubf WHERE j->>'name' ~* '^(hcode_prefixset|geocode_distribution|hcode_distribution|hcode_signature)'
  UNION ALL
    SELECT 'hcode.md', 'Encode-Decode', *
    FROM pubf WHERE j->>'name' ~* '^(varbit_to_int|vbit_to_baseh|baseh_|str_ggeohash_|str_geohash_|str_geouri)'
;
-- select file, grlabel, jinfo->>'name' as name from pgdoc.selected_docs;
select pgdoc.doc_UDF_showselected_asMD_file();
```

## Outros
```sql
-- all public UDF functions:
SELECT volat_file_write( '/tmp/lix00gen.md',
  pgdoc.doc_UDF_show_simple_asXHTML( 'public', '', 'ST_', false)::text 
);
```

By prefix:
```sql
-- 00 general:
SELECT volat_file_write( '/tmp/lix00gen.md',
  pgdoc.doc_UDF_show_simple_asXHTML( 'public', '^(iif|round|round|minutes|trunc_bin)$', '', false)::text 
);
-- 01 array:
SELECT volat_file_write( '/tmp/lix01arr.md',
  pgdoc.doc_UDF_show_simple_asXHTML( 'public', '^(pg_csv_head|pg_csv_head_tojsonb|jsonb_to_bigints|jsonb_to_bigints|unnest_2d_1d|array_.+)$', '', false)::text 
);
-- 01 python-string
SELECT volat_file_write( '/tmp/lix01py.md',
  pgdoc.doc_UDF_show_simple_asXHTML( 'public', '^(py3_return_version|str_to_normalized_unicode|yaml_to_jsonb|jsonb_to_yaml|file_exists|jsonb_mustache_render|yamlfile_to_jsonb)$', '', false)::text 
);
-- 02 string:
SELECT volat_file_write( '/tmp/lix02str.md',
  pgdoc.doc_UDF_show_simple_asXHTML( 'public', '^(to_bigint|to_integer|to_hex|stragg_prefix|str_urldecode|str_abbrev.+)$', '', false)::text 
);
-- 03-admin
-- ...

INSERT INTO pgdoc.assert(udf_pubid,assert_group,query,result) VALUES
  ('cbc3bb', 'general', 'SELECT iif(0=1,1,2)', '2' ),
  ('cbc3bb', 'general', E'SELECT iif(0=0,\'Hello\'::text,\'Bye\')', 'Hello' ) 
  -- ...
;
```

Convêm estruturar tudo isso nos scripts com target no *makefile* (tarefa pendente!). 

A construção final do documento (copia/cola das tabelas) é artezanal, mas as tabelas não podem ser alteradas manualmente. Havendo necessidade, criar seções específicas para comentar exemplos ou descrever mais detalhes sobre as funções. Os ASSERTS continuam sendo um importante ativo neste processo... O parser será outra importante ferramenta.

## Resultado

### 00 general
<table><tr><td> Function / Description / Example </td></tr><tr>
<td>
<b><code>iif(</code></b><i>boolean, anyelement, anyelement</i><b><code>)</code> → </b> <i>anyelement</i>
<p class="pgdoc_comment">Immediate IF. Sintax sugar for the most frequent CASE-WHEN. Avoid with text, need explicit cast.</p>  
<p class="pgdoc_examples"><code>SELECT iif(0=1,1,2)</code> <br/> <code>SELECT iif(0=0,'Hello'::text,'Bye')</code></p>  
</td>
</tr><tr>
<td>
<b><code>round(</code></b><i>double precision, integer</i><b><code>)</code> → </b> <i>numeric</i>
<p class="pgdoc_comment">Cast for ROUND(float,x). Useful for SUM, AVG, etc. See also https://stackoverflow.com/a/20934099/287948.</p>  
</td>
</tr><tr>
<td>
<b><code>round(</code></b><i>double precision, double precision</i><b><code>)</code> → </b> <i>float8</i>
<p class="pgdoc_comment">ROUND by accuracy. See Round9 at https://stackoverflow.com/a/20933882/287948</p>  
</td>
</tr><tr>
<td>
<b><code>trunc_bin(</code></b><i>bigint, integer</i><b><code>)</code> → </b> <i>int8</i>

</td>
</tr></table>


### 01 array
<table><tr><td> Function / Description / Example </td></tr><tr>
<td>
<b><code>array_agg_cat(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_agg_cat_distinct(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_cat_distinct(</code></b><i>anyarray, anyarray</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_distinct_sort(</code></b><i>anyarray, boolean</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_fastsort(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_fillto(</code></b><i>anyarray, integer, anyelement</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_fillto_duo(</code></b><i>anyarray, anyarray, anyelement, anyarray, anyarray</i><b><code>)</code> → </b> <i>record</i>

</td>
</tr><tr>
<td>
<b><code>array_is_allsame(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>bool</i>

</td>
</tr><tr>
<td>
<b><code>array_last(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyelement</i>

</td>
</tr><tr>
<td>
<b><code>array_last_butnot(</code></b><i>anyarray, anyarray</i><b><code>)</code> → </b> <i>anyelement</i>

</td>
</tr><tr>
<td>
<b><code>array_last_butnot(</code></b><i>anyarray, anyelement</i><b><code>)</code> → </b> <i>anyelement</i>

</td>
</tr><tr>
<td>
<b><code>array_merge_sort(</code></b><i>anyarray, anyarray, boolean</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_reduce_dim(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_sample(</code></b><i>anyarray, integer</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>array_subtract(</code></b><i>anyarray, anyarray, boolean</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr><tr>
<td>
<b><code>jsonb_to_bigints(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>_int8</i>
<p class="pgdoc_comment">Casts JSON array of non-floating numbers to SQL array of bigints.</p>  
</td>
</tr><tr>
<td>
<b><code>pg_csv_head(</code></b><i>text, text, bigint</i><b><code>)</code> → </b> <i>_text</i>
<p class="pgdoc_comment">Devolve array do header de um arquivo CSV com separador estrito, lendo apenas primeiros bytes.</p>  
</td>
</tr><tr>
<td>
<b><code>pg_csv_head_tojsonb(</code></b><i>text, boolean, text, bigint, boolean</i><b><code>)</code> → </b> <i>jsonb</i>

</td>
</tr><tr>
<td>
<b><code>unnest_2d_1d(</code></b><i>anyarray, anyarray</i><b><code>)</code> → </b> <i>anyarray</i>

</td>
</tr></table>


### python
<table><tr><td> Function / Description / Example </td></tr><tr>
<td>
<b><code>file_exists(</code></b><i>text</i><b><code>)</code> → </b> <i>bool</i>

</td>
</tr><tr>
<td>
<b><code>jsonb_mustache_render(</code></b><i>text, jsonb, text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>jsonb_to_yaml(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>py3_return_version(</code></b><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>str_to_normalized_unicode(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>yaml_to_jsonb(</code></b><i>text</i><b><code>)</code> → </b> <i>jsonb</i>

</td>
</tr><tr>
<td>
<b><code>yamlfile_to_jsonb(</code></b><i>text</i><b><code>)</code> → </b> <i>jsonb</i>

</td>
</tr></table>

### 02 string
<table><tr><td> Function / Description / Example </td></tr><tr>
<td>
<b><code>str_abbrev_minscore(</code></b><i>text, text, text, text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>str_abbrev_regex(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>str_urldecode(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>stragg_prefix(</code></b><i>text, ARRAY, text</i><b><code>)</code> → </b> <i>text</i>

</td>
</tr><tr>
<td>
<b><code>to_bigint(</code></b><i>text</i><b><code>)</code> → </b> <i>int8</i>

</td>
</tr><tr>
<td>
<b><code>to_hex(</code></b><i>ARRAY, integer</i><b><code>)</code> → </b> <i>_text</i>

</td>
</tr><tr>
<td>
<b><code>to_integer(</code></b><i>text</i><b><code>)</code> → </b> <i>int4</i>

</td>
</tr></table>
