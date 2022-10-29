<table class="pgdoc_tab"><tr><td> Function / Description / Example </td></tr><tr>
<td>
  <b><code>_postgis_deprecate(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>void</i>
  <p class="pgdoc_args">Argument names: <i>oldname text, newname text, version text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_postgis_index_extent(</code></b><i>regclass, text</i><b><code>)</code> → </b> <i>box2d</i>
  <p class="pgdoc_args">Argument names: <i>tbl regclass, col text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_postgis_join_selectivity(</code></b><i>regclass, text, regclass, text, text</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>regclass, text, regclass, text, text DEFAULT '2'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_postgis_pgsql_version(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>_postgis_scripts_pgsql_version(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>_postgis_selectivity(</code></b><i>regclass, text, USER-DEFINED, text</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>tbl regclass, att_name text, geom geometry, mode text DEFAULT '2'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_postgis_stats(</code></b><i>regclass, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>tbl regclass, att_name text, text DEFAULT '2'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_3ddfullywithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_3ddwithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_3dintersects(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_asgml(</code></b><i>integer, USER-DEFINED, integer, integer, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>integer, geometry, integer, integer, text, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_asx3d(</code></b><i>integer, USER-DEFINED, integer, integer, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>integer, geometry, integer, integer, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_bestsrid(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_bestsrid(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_concavehull(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>param_inputgeom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_contains(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_containsproperly(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_coveredby(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_coveredby(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_covers(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_covers(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_crosses(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_dfullywithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_distancetree(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography, double precision, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_distancetree(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_distanceuncached(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography, double precision, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_distanceuncached(</code></b><i>USER-DEFINED, USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_distanceuncached(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_dwithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_dwithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography, tolerance double precision, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_dwithinuncached(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography, double precision, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_dwithinuncached(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_equals(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_expand(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geography</i>
  <p class="pgdoc_args">Argument names: <i>geography, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_geomfromgml(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>_st_intersects(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_linecrossingdirection(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>line1 geometry, line2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_longestline(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_maxdistance(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_orderingequals(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_overlaps(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_pointoutside(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geography</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_sortablehash(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int8</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_touches(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_voronoi(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>g1 geometry, clip geometry DEFAULT NULL::geometry, tolerance double precision DEFAULT 0.0, return_polygons boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>_st_within(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>addauth(</code></b><i>text</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: auth_token - Adds an authorization token to be used in the current transaction.</p>  
</td>
</tr><tr>
<td>
  <b><code>addgeometrycolumn(</code></b><i>character varying, character varying, character varying, character varying, integer, character varying, integer, boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: catalog_name, schema_name, table_name, column_name, srid, type, dimension, use_typmod=true - Adds a geometry column to an existing table.</p>  
  <p class="pgdoc_args">Argument names: <i>catalog_name character varying, schema_name character varying, table_name character varying, column_name character varying, new_srid_in integer, new_type character varying, new_dim integer, use_typmod boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>addgeometrycolumn(</code></b><i>character varying, character varying, character varying, integer, character varying, integer, boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: schema_name, table_name, column_name, srid, type, dimension, use_typmod=true - Adds a geometry column to an existing table.</p>  
  <p class="pgdoc_args">Argument names: <i>schema_name character varying, table_name character varying, column_name character varying, new_srid integer, new_type character varying, new_dim integer, use_typmod boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>addgeometrycolumn(</code></b><i>character varying, character varying, integer, character varying, integer, boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: table_name, column_name, srid, type, dimension, use_typmod=true - Adds a geometry column to an existing table.</p>  
  <p class="pgdoc_args">Argument names: <i>table_name character varying, column_name character varying, new_srid integer, new_type character varying, new_dim integer, use_typmod boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_agg_cat_distinct(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>
</td>
</tr><tr>
<td>
  <b><code>array_cat_distinct(</code></b><i>anyarray, anyarray</i><b><code>)</code> → </b> <i>anyarray</i>
  <p class="pgdoc_args">Argument names: <i>a anyarray, b anyarray</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_concat_agg(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>
</td>
</tr><tr>
<td>
  <b><code>array_distinct_sort(</code></b><i>anyarray, boolean</i><b><code>)</code> → </b> <i>anyarray</i>
  <p class="pgdoc_args">Argument names: <i>anyarray, p_no_null boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_fastsort(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>
</td>
</tr><tr>
<td>
  <b><code>array_fillto(</code></b><i>anyarray, integer, anyelement</i><b><code>)</code> → </b> <i>anyarray</i>
  <p class="pgdoc_args">Argument names: <i>p_array anyarray, p_len integer, p_null anyelement DEFAULT NULL::unknown</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_fillto_duo(</code></b><i>anyarray, anyarray, anyelement, anyarray, anyarray</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>anyarray, anyarray, anyelement DEFAULT NULL::unknown</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_is_allsame(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>array_last(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyelement</i>
  <p class="pgdoc_args">Argument names: <i>p_input anyarray</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_last_butnot(</code></b><i>anyarray, anyarray</i><b><code>)</code> → </b> <i>anyelement</i>
  <p class="pgdoc_args">Argument names: <i>p_input anyarray, p_not anyarray</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_last_butnot(</code></b><i>anyarray, anyelement</i><b><code>)</code> → </b> <i>anyelement</i>
  <p class="pgdoc_args">Argument names: <i>p_input anyarray, p_not anyelement</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_merge_sort(</code></b><i>anycompatiblearray, anycompatiblearray, boolean</i><b><code>)</code> → </b> <i>anycompatiblearray</i>
  <p class="pgdoc_args">Argument names: <i>anycompatiblearray, anycompatiblearray, boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_reduce_dim(</code></b><i>anyarray</i><b><code>)</code> → </b> <i>anyarray</i>
</td>
</tr><tr>
<td>
  <b><code>array_sample(</code></b><i>anyarray, integer</i><b><code>)</code> → </b> <i>anyarray</i>
  <p class="pgdoc_args">Argument names: <i>p_items anyarray, p_qt integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>array_subtract(</code></b><i>anyarray, anyarray, boolean</i><b><code>)</code> → </b> <i>anyarray</i>
  <p class="pgdoc_args">Argument names: <i>p_a anyarray, p_b anyarray, p_empty_to_null boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>base36_encode(</code></b><i>bigint</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>digits bigint</i></p>  
</td>
</tr><tr>
<td>
  <b><code>baseh_to_vbit(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>varbit</i>
  <p class="pgdoc_args">Argument names: <i>p_val text, p_base integer DEFAULT 4</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box</i>
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box2d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: geom - Returns a BOX2D representing the 2D extent of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box2d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box2d</i>
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box2d_in(</code></b><i>cstring</i><b><code>)</code> → </b> <i>box2d</i>
</td>
</tr><tr>
<td>
  <b><code>box2d_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>box2d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box2df_in(</code></b><i>cstring</i><b><code>)</code> → </b> <i>box2df</i>
</td>
</tr><tr>
<td>
  <b><code>box2df_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box3d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box3d</i>
    <p class="pgdoc_comment">args: geom - Returns a BOX3D representing the 3D extent of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box3d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box3d</i>
  <p class="pgdoc_args">Argument names: <i>box2d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box3d_in(</code></b><i>cstring</i><b><code>)</code> → </b> <i>box3d</i>
</td>
</tr><tr>
<td>
  <b><code>box3d_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>box3dtobox(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box</i>
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>bytea(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>bytea(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>checkauth(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_schema_name, a_table_name, a_key_column_name - Creates a trigger on a table to prevent/allow updates and deletes of rows based on authorization token.</p>  
</td>
</tr><tr>
<td>
  <b><code>checkauth(</code></b><i>text, text</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_table_name, a_key_column_name - Creates a trigger on a table to prevent/allow updates and deletes of rows based on authorization token.</p>  
</td>
</tr><tr>
<td>
  <b><code>checkauthtrigger(</code></b><b><code>)</code> → </b> <i>trigger</i>
</td>
</tr><tr>
<td>
  <b><code>contains_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>box2df, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>contains_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>box2df, box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>contains_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>csv_to_jsonb(</code></b><i>text, ARRAY, text</i><b><code>)</code> → </b> <i>jsonb</i>
    <p class="pgdoc_comment">Atomic SQL-to-JSON datatypes convertions, starting from CSV lines and its column definition</p>  
  <p class="pgdoc_args">Argument names: <i>p_info text, coltypes_sql text[], rgx_sep text DEFAULT '\|'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>decimal_zeros(</code></b><i>double precision, integer</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>x double precision, d_correction integer DEFAULT 1</i></p>  
</td>
</tr><tr>
<td>
  <b><code>disablelongtransactions(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Disables long transaction support.</p>  
</td>
</tr><tr>
<td>
  <b><code>doc_udf_show(</code></b><i>text, text, text, oid, oid, text, text, text, text, text, text, text, text</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Show all information about an User Defined Function (UDF), by its OID, or listing all functions by LIKE filter.</p>  
  <p class="pgdoc_args">Argument names: <i>p_schema_name text DEFAULT NULL::text, p_name_like text DEFAULT ''::text, p_name_notlike text DEFAULT ''::text, p_oid oid DEFAULT NULL::oid</i></p>  
</td>
</tr><tr>
<td>
  <b><code>doc_udf_show_simple(</code></b><i>text, text, text, oid, text, oid, text, text, ARRAY, text, text, text, text</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_schema_name text DEFAULT NULL::text, p_name_like text DEFAULT ''::text, p_name_notlike text DEFAULT ''::text, p_oid oid DEFAULT NULL::oid</i></p>  
</td>
</tr><tr>
<td>
  <b><code>doc_udf_show_simplified_signature(</code></b><i>text, text, text, text, USER-DEFINED, USER-DEFINED, ARRAY</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Show name and simplified argument list about an User Defined Function (UDF), by its name or listing all functions by LIKE filter. Useful for namespace analyses</p>  
  <p class="pgdoc_args">Argument names: <i>p_schema_name text DEFAULT NULL::text, p_name_like text DEFAULT ''::text, p_name_notlike text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>doc_udf_transparent_id(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Offers a public eternal identifier for a function, important to JOINS in the documentation schema.</p>  
  <p class="pgdoc_args">Argument names: <i>name_expression text, md5_digits integer DEFAULT 6</i></p>  
</td>
</tr><tr>
<td>
  <b><code>doc_udf_transparent_id(</code></b><i>text, text, ARRAY, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Prepare the standard parameters for doc_UDF_transparent_id().</p>  
  <p class="pgdoc_args">Argument names: <i>schema_name text, name text, arguments_simplified text[], md5_digits integer DEFAULT 6</i></p>  
</td>
</tr><tr>
<td>
  <b><code>doc_udf_transparent_id(</code></b><i>text, ARRAY, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Prepare parameters for doc_UDF_transparent_id().</p>  
  <p class="pgdoc_args">Argument names: <i>name text, arguments_simplified text[], md5_digits integer DEFAULT 6</i></p>  
</td>
</tr><tr>
<td>
  <b><code>dropgeometrycolumn(</code></b><i>character varying, character varying, character varying, character varying</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: catalog_name, schema_name, table_name, column_name - Removes a geometry column from a spatial table.</p>  
  <p class="pgdoc_args">Argument names: <i>catalog_name character varying, schema_name character varying, table_name character varying, column_name character varying</i></p>  
</td>
</tr><tr>
<td>
  <b><code>dropgeometrycolumn(</code></b><i>character varying, character varying, character varying</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: schema_name, table_name, column_name - Removes a geometry column from a spatial table.</p>  
  <p class="pgdoc_args">Argument names: <i>schema_name character varying, table_name character varying, column_name character varying</i></p>  
</td>
</tr><tr>
<td>
  <b><code>dropgeometrycolumn(</code></b><i>character varying, character varying</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: table_name, column_name - Removes a geometry column from a spatial table.</p>  
  <p class="pgdoc_args">Argument names: <i>table_name character varying, column_name character varying</i></p>  
</td>
</tr><tr>
<td>
  <b><code>dropgeometrytable(</code></b><i>character varying, character varying, character varying</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: catalog_name, schema_name, table_name - Drops a table and all its references in geometry_columns.</p>  
  <p class="pgdoc_args">Argument names: <i>catalog_name character varying, schema_name character varying, table_name character varying</i></p>  
</td>
</tr><tr>
<td>
  <b><code>dropgeometrytable(</code></b><i>character varying, character varying</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: schema_name, table_name - Drops a table and all its references in geometry_columns.</p>  
  <p class="pgdoc_args">Argument names: <i>schema_name character varying, table_name character varying</i></p>  
</td>
</tr><tr>
<td>
  <b><code>dropgeometrytable(</code></b><i>character varying</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: table_name - Drops a table and all its references in geometry_columns.</p>  
  <p class="pgdoc_args">Argument names: <i>table_name character varying</i></p>  
</td>
</tr><tr>
<td>
  <b><code>enablelongtransactions(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Enables long transaction support.</p>  
</td>
</tr><tr>
<td>
  <b><code>equals(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>file_exists(</code></b><i>text</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>p_file text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>find_srid(</code></b><i>character varying, character varying, character varying</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_schema_name, a_table_name, a_geomfield_name - Returns the SRID defined for a geometry column.</p>  
</td>
</tr><tr>
<td>
  <b><code>geocode_distribution_generate(</code></b><i>text, integer, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_relation text, p_geocode_size integer, p_sum boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geocode_distribution_generate(</code></b><i>text, boolean, text, integer, text, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_tabname text, p_ispoint boolean DEFAULT false, p_geom_col text DEFAULT 'geom'::text, p_geocode_size integer DEFAULT 5, p_geocode_function text DEFAULT 'ST_Geohash'::text, p_sum boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geog_brin_inclusion_add_value(</code></b><i>internal, internal, internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geography(</code></b><i>USER-DEFINED, integer, boolean</i><b><code>)</code> → </b> <i>geography</i>
  <p class="pgdoc_args">Argument names: <i>geography, integer, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geography</i>
</td>
</tr><tr>
<td>
  <b><code>geography(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geography</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_analyze(</code></b><i>internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geography_cmp(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_distance_knn(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_eq(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_ge(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_gist_compress(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geography_gist_consistent(</code></b><i>internal, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>internal, geography, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_gist_decompress(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geography_gist_distance(</code></b><i>internal, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>internal, geography, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_gist_penalty(</code></b><i>internal, internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geography_gist_picksplit(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geography_gist_same(</code></b><i>USER-DEFINED, USER-DEFINED, internal</i><b><code>)</code> → </b> <i>internal</i>
  <p class="pgdoc_args">Argument names: <i>box2d, box2d, internal</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_gist_union(</code></b><i>bytea, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geography_gt(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_in(</code></b><i>cstring, oid, integer</i><b><code>)</code> → </b> <i>geography</i>
</td>
</tr><tr>
<td>
  <b><code>geography_le(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_lt(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_overlaps(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_recv(</code></b><i>internal, oid, integer</i><b><code>)</code> → </b> <i>geography</i>
</td>
</tr><tr>
<td>
  <b><code>geography_send(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_spgist_choose_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geography_spgist_compress_nd(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geography_spgist_config_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geography_spgist_inner_consistent_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geography_spgist_leaf_consistent_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geography_spgist_picksplit_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geography_typmod_in(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>cstring[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geography_typmod_out(</code></b><i>integer</i><b><code>)</code> → </b> <i>cstring</i>
</td>
</tr><tr>
<td>
  <b><code>geohash_adjacent(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Optimizing.</p>  
  <p class="pgdoc_args">Argument names: <i>geohash text, direction integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_adjacent(</code></b><i>text, text</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">wrap for geohash_adjacent(text,int).</p>  
  <p class="pgdoc_args">Argument names: <i>geohash text, direction text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_adjacent2(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_geohash text, direction integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_cover_geoms(</code></b><i>USER-DEFINED, text, boolean, boolean, text, boolean, USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Geometry of geohash_cover() list, assuming a region delimited by the prefix.</p>  
  <p class="pgdoc_args">Argument names: <i>input_geom geometry, input_prefix text DEFAULT ''::text, onlycontained boolean DEFAULT false, force_scan boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_cover_list(</code></b><i>USER-DEFINED, text, boolean, boolean</i><b><code>)</code> → </b> <i>_text</i>
    <p class="pgdoc_comment">Geohash list of covering Geohashes, assuming a region delimited by the prefix. Returns null for incompatible prefixes, and 32 itens from prefix-contained geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>input_geom geometry, input_prefix text DEFAULT ''::text, onlycontained boolean DEFAULT NULL::boolean, force_scan boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_cover_testlist(</code></b><i>USER-DEFINED, text, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
    <p class="pgdoc_comment">Geohash jsonb object (geocode-is_contained pairs) of covering Geohashes, a wrap for geohash_cover_geoms function.</p>  
  <p class="pgdoc_args">Argument names: <i>input_geom geometry, input_prefix text DEFAULT ''::text, force_scan boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_covercontour_geoms(</code></b><i>USER-DEFINED, integer, text, text, USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Geohash cover of the contour.</p>  
  <p class="pgdoc_args">Argument names: <i>input_geom geometry, ghs_len integer DEFAULT 3, prefix0 text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_covercontour_geoms_splitarea(</code></b><i>USER-DEFINED, integer, double precision, text, text, USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>input_geom geometry, ghs_len integer DEFAULT 3, max_area_factor double precision DEFAULT 0.8, prefix0 text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_geomsfromprefix(</code></b><i>text, text, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Return a Geohash grid, the quadrilateral geometry of each child-cell and its geocode. The parameter is the Geohash the parent-cell, that will be a prefix for all child-cells.</p>  
  <p class="pgdoc_args">Argument names: <i>prefix text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_geomsmosaic(</code></b><i>ARRAY, USER-DEFINED, text, integer, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Return a mosaic the geometries of an arbitrary set of Geohashes, cuting, when exists, contained cells from its parent-cell.</p>  
  <p class="pgdoc_args">Argument names: <i>ghs_array text[], geom_mask geometry DEFAULT NULL::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_geomsmosaic(</code></b><i>jsonb, USER-DEFINED, text, integer, text, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Wrap for geohash_GeomsMosaic(text[]), adding a val column of text-type from input key-value pairs.</p>  
  <p class="pgdoc_args">Argument names: <i>ghs_set jsonb, geom_mask geometry DEFAULT NULL::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_geomsmosaic_jinfo(</code></b><i>jsonb, USER-DEFINED, text, jsonb, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Wrap for geohash_GeomMosaic(text[]), adding a val column of jsonb-type from input key-value pairs.</p>  
  <p class="pgdoc_args">Argument names: <i>ghs_set jsonb, geom_mask geometry DEFAULT NULL::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_geomsmosaic_jinfo(</code></b><i>jsonb, jsonb, USER-DEFINED, double precision, text, jsonb, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Wrap for geohash_GeomsMosaic_jinfo, adding optional area and density values</p>  
  <p class="pgdoc_args">Argument names: <i>ghs_set jsonb, opts jsonb, geom_mask geometry DEFAULT NULL::geometry, minimal_area double precision DEFAULT 1.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_neighbors_brute(</code></b><i>text</i><b><code>)</code> → </b> <i>_text</i>
    <p class="pgdoc_comment">Obtains Geohash neighbors by a brute-force algorithm. With erros, see https://gis.stackexchange.com/a/431410/7505</p>  
  <p class="pgdoc_args">Argument names: <i>hash text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geohash_neighbours(</code></b><i>text</i><b><code>)</code> → </b> <i>_text</i>
  <p class="pgdoc_args">Argument names: <i>geohash text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geojson_readfile_features(</code></b><i>text, text, integer, text, text, jsonb, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Reads a small GeoJSON file and transforms it into a table with a geometry column.</p>  
  <p class="pgdoc_args">Argument names: <i>f text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geojson_readfile_features_jgeom(</code></b><i>text, integer, integer, integer, text, jsonb, jsonb</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Reads a big GeoJSON file and transforms it into a table with a json-geometry column.</p>  
  <p class="pgdoc_args">Argument names: <i>file text, file_id integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geojson_readfile_headers(</code></b><i>text, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>f text, missing_ok boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geom2d_brin_inclusion_add_value(</code></b><i>internal, internal, internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geom3d_brin_inclusion_add_value(</code></b><i>internal, internal, internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geom4d_brin_inclusion_add_value(</code></b><i>internal, internal, internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>USER-DEFINED, integer, boolean</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry, integer, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>point</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>path</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>polygon</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>box2d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_above(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_analyze(</code></b><i>internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_below(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_cmp(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_contained_3d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_contains(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_contains_3d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_contains_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_distance_box(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_distance_centroid(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_distance_centroid_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_distance_cpa(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_eq(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_ge(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_compress_2d(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_compress_nd(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_consistent_2d(</code></b><i>internal, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_consistent_nd(</code></b><i>internal, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_decompress_2d(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_decompress_nd(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_distance_2d(</code></b><i>internal, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_distance_nd(</code></b><i>internal, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_penalty_2d(</code></b><i>internal, internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_penalty_nd(</code></b><i>internal, internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_picksplit_2d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_picksplit_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_same_2d(</code></b><i>USER-DEFINED, USER-DEFINED, internal</i><b><code>)</code> → </b> <i>internal</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, internal</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_same_nd(</code></b><i>USER-DEFINED, USER-DEFINED, internal</i><b><code>)</code> → </b> <i>internal</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry, internal</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_sortsupport_2d(</code></b><i>internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_union_2d(</code></b><i>bytea, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gist_union_nd(</code></b><i>bytea, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_gt(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_hash(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_in(</code></b><i>cstring</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_le(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_left(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_lt(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overabove(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overbelow(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overlaps(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overlaps_3d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overlaps_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overleft(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_overright(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_recv(</code></b><i>internal</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_right(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_same(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_same_3d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_same_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_send(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_sortsupport(</code></b><i>internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_choose_2d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_choose_3d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_choose_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_compress_2d(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_compress_3d(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_compress_nd(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_config_2d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_config_3d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_config_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_inner_consistent_2d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_inner_consistent_3d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_inner_consistent_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_leaf_consistent_2d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_leaf_consistent_3d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_leaf_consistent_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_picksplit_2d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_picksplit_3d(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_spgist_picksplit_nd(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_typmod_in(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>cstring[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_typmod_out(</code></b><i>integer</i><b><code>)</code> → </b> <i>cstring</i>
</td>
</tr><tr>
<td>
  <b><code>geometry_within(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometry_within_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometrytype(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: geomA - Returns the type of a geometry as text.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geometrytype(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>geomfromewkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geomfromewkt(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>get_proj4_from_srid(</code></b><i>integer</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>gettransactionid(</code></b><b><code>)</code> → </b> <i>xid</i>
</td>
</tr><tr>
<td>
  <b><code>gidx_in(</code></b><i>cstring</i><b><code>)</code> → </b> <i>gidx</i>
</td>
</tr><tr>
<td>
  <b><code>gidx_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>gidx</i></p>  
</td>
</tr><tr>
<td>
  <b><code>gserialized_gist_joinsel_2d(</code></b><i>internal, oid, internal, smallint</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>gserialized_gist_joinsel_nd(</code></b><i>internal, oid, internal, smallint</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>gserialized_gist_sel_2d(</code></b><i>internal, oid, internal, integer</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>gserialized_gist_sel_nd(</code></b><i>internal, oid, internal, integer</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_format(</code></b><i>jsonb, boolean, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_perc boolean DEFAULT true, p_glink text DEFAULT ''::text, p_sep text DEFAULT ', '::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_kpis(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce(</code></b><i>jsonb, integer, integer, integer, integer, integer</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_threshold integer DEFAULT NULL::integer, p_threshold_sum integer DEFAULT NULL::integer, p_heuristic integer DEFAULT 1</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce(</code></b><i>jsonb, integer, integer, jsonb</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, hcode_parameters jsonb DEFAULT NULL::jsonb</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce_pre_raw(</code></b><i>jsonb, integer, integer, integer, integer, double precision, text, integer, integer, integer, jsonb</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_threshold integer DEFAULT NULL::integer, p_threshold_sum integer DEFAULT NULL::integer, p_percentile double precision DEFAULT 0.5</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce_pre_raw_alt(</code></b><i>jsonb, integer, integer, integer, integer, text, integer, integer, integer, boolean, ARRAY</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_size_max integer DEFAULT 1, p_threshold_sum integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce_recursive_pre_raw_alt(</code></b><i>jsonb, integer, integer, integer, integer, text, integer, integer, integer, boolean, ARRAY</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_size_max integer DEFAULT 1, p_threshold_sum integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce_recursive_raw(</code></b><i>jsonb, integer, integer, integer, integer, integer, smallint, text, integer, integer, integer, jsonb</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_threshold integer DEFAULT NULL::integer, p_threshold_sum integer DEFAULT NULL::integer, p_heuristic integer DEFAULT 1, ctrl_recursions smallint DEFAULT 1</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce_recursive_raw(</code></b><i>jsonb, integer, integer, jsonb, smallint, text, integer, integer, integer, jsonb</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, hcode_parameters jsonb DEFAULT NULL::jsonb, ctrl_recursions smallint DEFAULT 1</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_distribution_reduce_recursive_raw_alt(</code></b><i>jsonb, integer, integer, integer, integer, integer, text, bigint, bigint, bigint, boolean, ARRAY</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_size_max integer DEFAULT 1, p_threshold_sum integer DEFAULT NULL::integer, p_threshold_min integer DEFAULT 1000</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_prefixset_element(</code></b><i>text, ARRAY</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_check text, p_prefixes text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_prefixset_element(</code></b><i>text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_check text, p_prefixeset_regex text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_prefixset_element_slower(</code></b><i>text, ARRAY</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_check text, p_prefixes text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_prefixset_isin(</code></b><i>text, text</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>p_check text, p_prefixeset_regex text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_prefixset_parse(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_prefixes text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_signature_reduce(</code></b><i>jsonb, integer, integer, real, integer</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_percentile real DEFAULT 0.75, p_heuristic integer DEFAULT 1</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_signature_reduce(</code></b><i>jsonb, integer, integer, jsonb</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, hcode_parameters jsonb DEFAULT NULL::jsonb</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_signature_reduce_pre_raw(</code></b><i>jsonb, integer, integer, double precision, text, integer, integer, integer, jsonb</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_percentile double precision DEFAULT 0.5</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcode_signature_reduce_recursive_raw(</code></b><i>jsonb, integer, integer, real, integer, smallint, text, integer, integer, integer, jsonb</i><b><code>)</code> → </b> <i>record</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_left_erode integer DEFAULT 1, p_size_min integer DEFAULT 1, p_percentile real DEFAULT 0.75, p_heuristic integer DEFAULT 1, ctrl_recursions smallint DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>hcodes_common_prefix(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Longest Common Prefix of a set of hcodes, sorting array</p>  
  <p class="pgdoc_args">Argument names: <i>a text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>iif(</code></b><i>boolean, anyelement, anyelement</i><b><code>)</code> → </b> <i>anyelement</i>
    <p class="pgdoc_comment">Immediate IF. Sintax sugar for the most frequent CASE-WHEN. Avoid with text, need explicit cast.</p>  
  <p class="pgdoc_args">Argument names: <i>condition boolean, true_result anyelement, false_result anyelement</i></p>  
</td>
</tr><tr>
<td>
  <b><code>is_contained_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>box2df, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>is_contained_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>box2df, box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>is_contained_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>json(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>json</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>json_pretty_lines(</code></b><i>json, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Format JSON like jsonB_pretty() to return one item per line: 0 = to_text with no formating, 1=standard Pretty, 2=GeoJSON preserving type, 3=GeoJSON removing type, 4=compact form</p>  
  <p class="pgdoc_args">Argument names: <i>j_input json, opt integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_mustache_render(</code></b><i>text, jsonb, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>tpl text, i jsonb, partials_path text DEFAULT '/var/gits/_dg/preserv/src/maketemplates/'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_object_keys_asarray(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>_text</i>
  <p class="pgdoc_args">Argument names: <i>j jsonb</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_object_length(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>jsonb_objslice(</code></b><i>text, jsonb, text</i><b><code>)</code> → </b> <i>jsonb</i>
    <p class="pgdoc_comment">Get the first path-result as keyname-result object.</p>  
  <p class="pgdoc_args">Argument names: <i>key text, j jsonb, rename text DEFAULT NULL::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_objslice(</code></b><i>ARRAY, jsonb, ARRAY</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>keys text[], j jsonb, renames text[] DEFAULT NULL::text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_objslice(</code></b><i>jsonpath, jsonb, text</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>keypath jsonpath, j jsonb, keyname text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_pg_stat_file(</code></b><i>text, boolean, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
    <p class="pgdoc_comment">Convert pg_stat_file() information in JSONb, adding option to include MD5 digest and filename.</p>  
  <p class="pgdoc_args">Argument names: <i>f text, add_md5 boolean DEFAULT false, missing_ok boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_pretty(</code></b><i>jsonb, boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Extends jsonb_pretty() to return canonical compact form when true</p>  
  <p class="pgdoc_args">Argument names: <i>jsonb, compact boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_pretty_lines(</code></b><i>jsonb, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>j_input jsonb, opt integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_rename(</code></b><i>jsonb, text, text</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>js jsonb, nmold text, nmnew text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_strip_nulls(</code></b><i>jsonb, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
    <p class="pgdoc_comment">Extends jsonb_strip_nulls to return NULL instead empty</p>  
  <p class="pgdoc_args">Argument names: <i>p_input jsonb, p_ret_empty boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_aggmerge(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>jsonb</i>
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_check(</code></b><i>jsonb, text</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>jsonb, text DEFAULT 'numeric'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_maxval(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_merge(</code></b><i>jsonb, jsonb</i><b><code>)</code> → </b> <i>jsonb</i>
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_merge(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>jsonb[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_output(</code></b><i>jsonb, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_j jsonb, p_sep text DEFAULT ', '::text, p_prefix text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_summable_values(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>jsonb_to_bigints(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>_int8</i>
    <p class="pgdoc_comment">Casts JSON array of non-floating numbers to SQL array of bigints.</p>  
  <p class="pgdoc_args">Argument names: <i>p_j jsonb</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_to_yaml(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_jsonb text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>jsonb_to_yaml(</code></b><i>text, boolean</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_jsonb text, flow_style boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>lexname_to_unix(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Convert URN LEX jurisdiction string to camel-case filename for Unix-like file systems.</p>  
  <p class="pgdoc_args">Argument names: <i>p_lexname text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>lockrow(</code></b><i>text, text, text, text, timestamp without time zone</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_schema_name, a_table_name, a_row_key, an_auth_token, expire_dt - Sets lock/authorization for a row in a table.</p>  
</td>
</tr><tr>
<td>
  <b><code>lockrow(</code></b><i>text, text, text, text</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>lockrow(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_table_name, a_row_key, an_auth_token - Sets lock/authorization for a row in a table.</p>  
</td>
</tr><tr>
<td>
  <b><code>lockrow(</code></b><i>text, text, text, timestamp without time zone</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_table_name, a_row_key, an_auth_token, expire_dt - Sets lock/authorization for a row in a table.</p>  
</td>
</tr><tr>
<td>
  <b><code>longtransactionsenabled(</code></b><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>overlaps_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>box2df, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>box2df, box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, box2df</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_geog(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>gidx, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_geog(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>gidx, gidx</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_geog(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geography, gidx</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>gidx, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>gidx, gidx</i></p>  
</td>
</tr><tr>
<td>
  <b><code>overlaps_nd(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, gidx</i></p>  
</td>
</tr><tr>
<td>
  <b><code>path(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>path</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pg_csv_head(</code></b><i>text, text, bigint</i><b><code>)</code> → </b> <i>_text</i>
    <p class="pgdoc_comment">Devolve array do header de um arquivo CSV com separador estrito, lendo apenas primeiros bytes.</p>  
  <p class="pgdoc_args">Argument names: <i>filename text, separator text DEFAULT ','::text, linesize bigint DEFAULT 9000</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pg_csv_head_tojsonb(</code></b><i>text, boolean, text, bigint, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>filename text, tolower boolean DEFAULT false, separator text DEFAULT ','::text, linesize bigint DEFAULT 9000, is_idx_json boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pg_relation_lines(</code></b><i>text</i><b><code>)</code> → </b> <i>int8</i>
    <p class="pgdoc_comment">run COUNT(*), a complement for pg_relation_size() function.</p>  
  <p class="pgdoc_args">Argument names: <i>p_tablename text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pg_tablestruct_dump_totext(</code></b><i>text, ARRAY, ARRAY</i><b><code>)</code> → </b> <i>_text</i>
    <p class="pgdoc_comment">Extraxcts column descriptors of a table. Used in ingest.fdw_generate_getclone() function. Optional adds to the end.</p>  
  <p class="pgdoc_args">Argument names: <i>p_tabname text, p_ignore text[] DEFAULT NULL::text[], p_add text[] DEFAULT NULL::text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pgis_asflatgeobuf_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asflatgeobuf_transfn(</code></b><i>internal, anyelement</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asflatgeobuf_transfn(</code></b><i>internal, anyelement, boolean</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asflatgeobuf_transfn(</code></b><i>internal, anyelement, boolean, text</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asgeobuf_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asgeobuf_transfn(</code></b><i>internal, anyelement</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asgeobuf_transfn(</code></b><i>internal, anyelement, text</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_combinefn(</code></b><i>internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_deserialfn(</code></b><i>bytea, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_serialfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_transfn(</code></b><i>internal, anyelement</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_transfn(</code></b><i>internal, anyelement, text</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_transfn(</code></b><i>internal, anyelement, text, integer</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_transfn(</code></b><i>internal, anyelement, text, integer, text</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_asmvt_transfn(</code></b><i>internal, anyelement, text, integer, text, text</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_accum_transfn(</code></b><i>internal, USER-DEFINED</i><b><code>)</code> → </b> <i>internal</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_accum_transfn(</code></b><i>internal, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>internal</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_accum_transfn(</code></b><i>internal, USER-DEFINED, double precision, integer</i><b><code>)</code> → </b> <i>internal</i>
  <p class="pgdoc_args">Argument names: <i>internal, geometry, double precision, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_clusterintersecting_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>_geometry</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_clusterwithin_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>_geometry</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_collect_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_makeline_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_polygonize_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>pgis_geometry_union_finalfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>point(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>point</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>polygon(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>polygon</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>populate_geometry_columns(</code></b><i>boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: use_typmod=true - Ensures geometry columns are defined with type modifiers or have appropriate spatial constraints.</p>  
  <p class="pgdoc_args">Argument names: <i>use_typmod boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>populate_geometry_columns(</code></b><i>oid, boolean</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: relation_oid, use_typmod=true - Ensures geometry columns are defined with type modifiers or have appropriate spatial constraints.</p>  
  <p class="pgdoc_args">Argument names: <i>tbl_oid oid, use_typmod boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_addbbox(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Add bounding box to the geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_cache_bbox(</code></b><b><code>)</code> → </b> <i>trigger</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_constraint_dims(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geomschema text, geomtable text, geomcolumn text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_constraint_srid(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geomschema text, geomtable text, geomcolumn text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_constraint_type(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>varchar</i>
  <p class="pgdoc_args">Argument names: <i>geomschema text, geomtable text, geomcolumn text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_dropbbox(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Drop the bounding box cache from the geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_extensions_upgrade(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Packages and upgrades PostGIS extensions (e.g. postgis_raster,postgis_topology, postgis_sfcgal) to latest available version.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_full_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Reports full PostGIS version and build configuration infos.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_geos_noop(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_geos_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the GEOS library.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_getbbox(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box2d</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_hasbbox(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: geomA - Returns TRUE if the bbox of this geometry is cached, FALSE otherwise.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_index_supportfn(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_lib_build_date(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns build date of the PostGIS library.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_lib_revision(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_lib_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the PostGIS library.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_libjson_version(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_liblwgeom_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the liblwgeom library. This should match the version of PostGIS.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_libprotobuf_version(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_libxml_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the libxml2 library.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_noop(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_proj_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the PROJ4 library.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_scripts_build_date(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns build date of the PostGIS scripts.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_scripts_installed(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns version of the PostGIS scripts installed in this database.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_scripts_released(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the postgis.sql script released with the installed PostGIS lib.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_svn_version(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_transform_geometry(</code></b><i>USER-DEFINED, text, text, integer</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, text, text, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_type_name(</code></b><i>character varying, integer, boolean</i><b><code>)</code> → </b> <i>varchar</i>
  <p class="pgdoc_args">Argument names: <i>geomname character varying, coord_dimension integer, use_new_name boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_typmod_dims(</code></b><i>integer</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_typmod_srid(</code></b><i>integer</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_typmod_type(</code></b><i>integer</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>postgis_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns PostGIS version number and compile-time options.</p>  
</td>
</tr><tr>
<td>
  <b><code>postgis_wagyu_version(</code></b><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Returns the version number of the internal Wagyu library.</p>  
</td>
</tr><tr>
<td>
  <b><code>py3_return_version(</code></b><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>rel_columns(</code></b><i>text, text</i><b><code>)</code> → </b> <i>_text</i>
  <p class="pgdoc_args">Argument names: <i>p_relname text, p_schemaname text DEFAULT NULL::text</i></p>  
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
  <p class="pgdoc_args">Argument names: <i>input double precision, accuracy double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>round(</code></b><i>ARRAY, double precision</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">ROUND array of floats by accuracy. A wrap for ROUND(float,float).</p>  
  <p class="pgdoc_args">Argument names: <i>input double precision[], accuracy double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>round_minutes(</code></b><i>timestamp without time zone, integer</i><b><code>)</code> → </b> <i>timestamp</i>
  <p class="pgdoc_args">Argument names: <i>input timestamp without time zone, countunit_minutes integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>round_minutes(</code></b><i>timestamp without time zone, integer, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>input timestamp without time zone, countunit_minutes integer, str_format text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>spheroid_in(</code></b><i>cstring</i><b><code>)</code> → </b> <i>spheroid</i>
</td>
</tr><tr>
<td>
  <b><code>spheroid_out(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>cstring</i>
  <p class="pgdoc_args">Argument names: <i>spheroid</i></p>  
</td>
</tr><tr>
<td>
  <b><code>sql_parse_selectcols(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>_text</i>
  <p class="pgdoc_args">Argument names: <i>selcols text[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>sql_parse_selectcols_simple(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>s text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>srid_utmzone_from4326(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>srid_utmzone_title(</code></b><i>integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_srid integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>srid_utmzone_title(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dclosestpoint(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 3D point on g1 that is closest to g2. This is the first point of the 3D shortest line.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3ddfullywithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3ddistance(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 3D cartesian minimum distance (based on spatial ref) between two geometries in projected units.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3ddwithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dextent(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box3d</i>
    <p class="pgdoc_comment">args: geomfield - Aggregate function that returns the 3D bounding box of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dintersects(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dlength(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_3dlinestring - Returns the 3D length of a linear geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dlineinterpolatepoint(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_linestring, a_fraction - Returns a point interpolated along a 3D line at a fractional location.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dlongestline(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 3D longest line between two geometries</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dmakebox(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>box3d</i>
    <p class="pgdoc_comment">args: point3DLowLeftBottom, point3DUpRightTop - Creates a BOX3D defined by two 3D point geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dmaxdistance(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 3D cartesian maximum distance (based on spatial ref) between two geometries in projected units.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dperimeter(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geomA - Returns the 3D perimeter of a polygonal geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_3dshortestline(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 3D shortest line between two geometries</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_addmeasure(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom_mline, measure_start, measure_end - Interpolates measures along a linear geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_addpoint(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: linestring, point - Add a point to a LineString.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_addpoint(</code></b><i>USER-DEFINED, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: linestring, point, position = -1 - Add a point to a LineString.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_affine(</code></b><i>USER-DEFINED, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, a, b, c, d, e, f, g, h, i, xoff, yoff, zoff - Apply a 3D affine transformation to a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_affine(</code></b><i>USER-DEFINED, double precision, double precision, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, a, b, d, e, xoff, yoff - Apply a 3D affine transformation to a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_angle(</code></b><i>USER-DEFINED, USER-DEFINED, USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: point1, point2, point3, point4 - Returns the angle between two vectors defined by 3 or 4 points, or 2 lines.</p>  
  <p class="pgdoc_args">Argument names: <i>pt1 geometry, pt2 geometry, pt3 geometry, pt4 geometry DEFAULT '0101000000000000000000F87F000000000000F87F'::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_angle(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: line1, line2 - Returns the angle between two vectors defined by 3 or 4 points, or 2 lines.</p>  
  <p class="pgdoc_args">Argument names: <i>line1 geometry, line2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_area(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1 - Returns the area of a polygonal geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_area(</code></b><i>USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geog, use_spheroid=true - Returns the area of a polygonal geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geog geography, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_area(</code></b><i>text</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>st_area2d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asbinary(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geometry, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asbinary(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asbinary(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asbinary(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geography, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asencodedpolyline(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, nprecision integer DEFAULT 5</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkb(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkb(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geometry, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkt(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkt(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkt(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkt(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geography, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asewkt(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>st_asflatgeobuf(</code></b><i>anyelement</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asflatgeobuf(</code></b><i>anyelement, boolean</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asflatgeobuf(</code></b><i>anyelement, boolean, text</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asgeobuf(</code></b><i>anyelement</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asgeobuf(</code></b><i>anyelement, text</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asgeojson(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, maxdecimaldigits integer DEFAULT 9, options integer DEFAULT 8</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgeojson(</code></b><i>record, text, integer, boolean</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>r record, geom_column text DEFAULT ''::text, maxdecimaldigits integer DEFAULT 9, pretty_bool boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgeojson(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geog geography, maxdecimaldigits integer DEFAULT 9, options integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgeojson(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>st_asgeojsonb(</code></b><i>USER-DEFINED, integer, integer, text, jsonb, text, text, boolean</i><b><code>)</code> → </b> <i>jsonb</i>
    <p class="pgdoc_comment">
Enhances ST_AsGeoJSON() PostGIS function.
Use ST_AsGeoJSONb( geom, 6, 1, osm_id::text, stable.element_properties(osm_id) - 'name:' ).
</p>  
  <p class="pgdoc_args">Argument names: <i>p_geom geometry, p_decimals integer DEFAULT 6, p_options integer DEFAULT 0, p_id text DEFAULT NULL::text, p_properties jsonb DEFAULT NULL::jsonb, p_name text DEFAULT NULL::text, p_title text DEFAULT NULL::text, p_id_as_int boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgml(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, maxdecimaldigits integer DEFAULT 15, options integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgml(</code></b><i>integer, USER-DEFINED, integer, integer, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>version integer, geom geometry, maxdecimaldigits integer DEFAULT 15, options integer DEFAULT 0, nprefix text DEFAULT NULL::text, id text DEFAULT NULL::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgml(</code></b><i>integer, USER-DEFINED, integer, integer, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>version integer, geog geography, maxdecimaldigits integer DEFAULT 15, options integer DEFAULT 0, nprefix text DEFAULT 'gml'::text, id text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgml(</code></b><i>USER-DEFINED, integer, integer, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geog geography, maxdecimaldigits integer DEFAULT 15, options integer DEFAULT 0, nprefix text DEFAULT 'gml'::text, id text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asgml(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>st_ashexewkb(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_ashexewkb(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_askml(</code></b><i>USER-DEFINED, integer, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, maxdecimaldigits integer DEFAULT 15, nprefix text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_askml(</code></b><i>USER-DEFINED, integer, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geog geography, maxdecimaldigits integer DEFAULT 15, nprefix text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_askml(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>st_aslatlontext(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, tmpl text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asmvt(</code></b><i>anyelement</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asmvt(</code></b><i>anyelement, text</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asmvt(</code></b><i>anyelement, text, integer</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asmvt(</code></b><i>anyelement, text, integer, text</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asmvt(</code></b><i>anyelement, text, integer, text, text</i><b><code>)</code> → </b> <i>bytea</i>
</td>
</tr><tr>
<td>
  <b><code>st_asmvtgeom(</code></b><i>USER-DEFINED, USER-DEFINED, integer, integer, boolean</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, bounds box2d, extent integer DEFAULT 4096, buffer integer DEFAULT 256, clip_geom boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_assvg(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, rel integer DEFAULT 0, maxdecimaldigits integer DEFAULT 15</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_assvg(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geog geography, rel integer DEFAULT 0, maxdecimaldigits integer DEFAULT 15</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_assvg(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>st_astext(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_astext(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_astext(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_astext(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geography, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_astext(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>st_astwkb(</code></b><i>USER-DEFINED, integer, integer, integer, boolean, boolean</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, prec integer DEFAULT NULL::integer, prec_z integer DEFAULT NULL::integer, prec_m integer DEFAULT NULL::integer, with_sizes boolean DEFAULT NULL::boolean, with_boxes boolean DEFAULT NULL::boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_astwkb(</code></b><i>ARRAY, ARRAY, integer, integer, integer, boolean, boolean</i><b><code>)</code> → </b> <i>bytea</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry[], ids bigint[], prec integer DEFAULT NULL::integer, prec_z integer DEFAULT NULL::integer, prec_m integer DEFAULT NULL::integer, with_sizes boolean DEFAULT NULL::boolean, with_boxes boolean DEFAULT NULL::boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_asx3d(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, maxdecimaldigits integer DEFAULT 15, options integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_azimuth(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: pointA, pointB - Returns the north-based azimuth of a line between two points.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_azimuth(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: pointA, pointB - Returns the north-based azimuth of a line between two points.</p>  
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_bdmpolyfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_bdpolyfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_boundary(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Returns the boundary of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_boundingdiagonal(</code></b><i>USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, fits=false - Returns the diagonal of a geometrys bounding box.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, fits boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_box2dfromgeohash(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>box2d</i>
  <p class="pgdoc_args">Argument names: <i>text, integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>USER-DEFINED, double precision, text</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, radius_of_buffer, buffer_style_parameters = ' - Computes a geometry covering all points within a given distance from a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, radius double precision, options text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>USER-DEFINED, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, radius_of_buffer, num_seg_quarter_circle - Computes a geometry covering all points within a given distance from a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, radius double precision, quadsegs integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geography</i>
  <p class="pgdoc_args">Argument names: <i>geography, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>USER-DEFINED, double precision, integer</i><b><code>)</code> → </b> <i>geography</i>
    <p class="pgdoc_comment">args: g1, radius_of_buffer, num_seg_quarter_circle - Computes a geometry covering all points within a given distance from a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geography, double precision, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>USER-DEFINED, double precision, text</i><b><code>)</code> → </b> <i>geography</i>
    <p class="pgdoc_comment">args: g1, radius_of_buffer, buffer_style_parameters - Computes a geometry covering all points within a given distance from a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geography, double precision, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>text, double precision</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>text, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_buffer(</code></b><i>text, double precision, text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_buildarea(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Creates a polygonal geometry formed by the linework of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_centroid(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1 - Returns the geometric center of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_centroid(</code></b><i>USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>geography</i>
    <p class="pgdoc_comment">args: g1, use_spheroid=true - Returns the geometric center of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geography, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_centroid(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_chaikinsmoothing(</code></b><i>USER-DEFINED, integer, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, nIterations = 1, preserveEndPoints = false - Returns a smoothed version of a geometry, using the Chaikin algorithm</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer DEFAULT 1, boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_cleangeometry(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clipbybox2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, box - Computes the portion of a geometry falling within a rectangle.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, box box2d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_closestpoint(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 2D point on g1 that is closest to g2. This is the first point of the shortest line.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_closestpointofapproach(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: track1, track2 - Returns a measure at the closest point of approach of two trajectories.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clusterdbscan(</code></b><i>USER-DEFINED, double precision, integer</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: geom, eps, minpoints - Window function that returns a cluster id for each input geometry using the DBSCAN algorithm.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, eps double precision, minpoints integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clusterintersecting(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>_geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clusterintersecting(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>_geometry</i>
    <p class="pgdoc_comment">args: g - Aggregate function that clusters the input geometries into connected sets.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clusterkmeans(</code></b><i>USER-DEFINED, integer, double precision</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: geom, number_of_clusters, max_radius - Window function that returns a cluster id for each input geometry using the K-means algorithm.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, k integer, max_radius double precision DEFAULT NULL::double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clusterwithin(</code></b><i>ARRAY, double precision</i><b><code>)</code> → </b> <i>_geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry[], double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_clusterwithin(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>_geometry</i>
    <p class="pgdoc_comment">args: g, distance - Aggregate function that clusters the input geometries by separation distance.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_collect(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Creates a GeometryCollection or Multi* geometry from a set of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_collect(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1_array - Creates a GeometryCollection or Multi* geometry from a set of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_collect(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1field - Creates a GeometryCollection or Multi* geometry from a set of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_collectionextract(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: collection, type - Given a geometry collection, returns a multi-geometry containing only elements of a specified type.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_collectionextract(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: collection - Given a geometry collection, returns a multi-geometry containing only elements of a specified type.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_collectionhomogenize(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: collection - Returns the simplest representation of a geometry collection.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_combinebbox(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>box3d</i>
  <p class="pgdoc_args">Argument names: <i>box3d, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_combinebbox(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>box3d</i>
  <p class="pgdoc_args">Argument names: <i>box3d, box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_combinebbox(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>box2d</i>
  <p class="pgdoc_args">Argument names: <i>box2d, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_concavehull(</code></b><i>USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, target_percent, allow_holes = false - Computes a possibly concave geometry that encloses all input geometry vertices</p>  
  <p class="pgdoc_args">Argument names: <i>param_geom geometry, param_pctconvex double precision, param_allow_holes boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_contains(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_containsproperly(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_convexhull(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Computes the convex hull of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_coorddim(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int2</i>
    <p class="pgdoc_comment">args: geomA - Return the coordinate dimension of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_coveredby(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_coveredby(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_coveredby(</code></b><i>text, text</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>st_covers(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_covers(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_covers(</code></b><i>text, text</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>st_cpawithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: track1, track2, dist - Tests if the closest point of approach of two trajectoriesis within the specified distance.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_crosses(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_curvetoline(</code></b><i>USER-DEFINED, double precision, integer, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: curveGeom, tolerance, tolerance_type, flags - Converts a geometry containing curves to a linear geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, tol double precision DEFAULT 32, toltype integer DEFAULT 0, flags integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_delaunaytriangles(</code></b><i>USER-DEFINED, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, tolerance, flags - Returns the Delaunay triangulation of the vertices of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>g1 geometry, tolerance double precision DEFAULT 0.0, flags integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dfullywithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_difference(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, geomB, gridSize = -1 - Computes a geometry representing the part of geometry A that does not intersect geometry B.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, gridsize double precision DEFAULT '-1.0'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dimension(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: g - Returns the topological dimension of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_disjoint(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_distance(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the distance between two geometry or geography values.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_distance(</code></b><i>USER-DEFINED, USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geog1, geog2, use_spheroid=true - Returns the distance between two geometry or geography values.</p>  
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_distance(</code></b><i>text, text</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>st_distancecpa(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: track1, track2 - Returns the distance between the closest point of approach of two trajectories.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_distancesphere(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geomlonlatA, geomlonlatB - Returns minimum distance in meters between two lon/lat geometries using a spherical earth model.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_distancespheroid(</code></b><i>USER-DEFINED, USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geomlonlatA, geomlonlatB, measurement_spheroid - Returns the minimum distance between two lon/lat geometries using a spheroidal earth model.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, spheroid</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dump(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry_dump</i>
    <p class="pgdoc_comment">args: g1 - Returns a set of geometry_dump rows for the components of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dumppoints(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry_dump</i>
    <p class="pgdoc_comment">args: geom - Returns a set of geometry_dump rows for the coordinates in a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dumprings(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry_dump</i>
    <p class="pgdoc_comment">args: a_polygon - Returns a set of geometry_dump rows for the exterior and interior rings of a Polygon.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dumpsegments(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry_dump</i>
    <p class="pgdoc_comment">args: geom - Returns a set of geometry_dump rows for the segments in a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dwithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dwithin(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography, tolerance double precision, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_dwithin(</code></b><i>text, text, double precision</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>st_endpoint(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g - Returns the last point of a LineString or CircularLineString.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_envelope(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1 - Returns a geometry representing the bounding box of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_equals(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_estimatedextent(</code></b><i>text, text, text, boolean</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: schema_name, table_name, geocolumn_name, parent_only - Returns the estimated extent of a spatial table.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_estimatedextent(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: schema_name, table_name, geocolumn_name - Returns the estimated extent of a spatial table.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_estimatedextent(</code></b><i>text, text</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: table_name, geocolumn_name - Returns the estimated extent of a spatial table.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_expand(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: box, units_to_expand - Returns a bounding box expanded from another bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box2d, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_expand(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: box, dx, dy - Returns a bounding box expanded from another bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box box2d, dx double precision, dy double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_expand(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>box3d</i>
    <p class="pgdoc_comment">args: box, units_to_expand - Returns a bounding box expanded from another bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_expand(</code></b><i>USER-DEFINED, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>box3d</i>
    <p class="pgdoc_comment">args: box, dx, dy, dz=0 - Returns a bounding box expanded from another bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box box3d, dx double precision, dy double precision, dz double precision DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_expand(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, units_to_expand - Returns a bounding box expanded from another bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_expand(</code></b><i>USER-DEFINED, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, dx, dy, dz=0, dm=0 - Returns a bounding box expanded from another bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, dx double precision, dy double precision, dz double precision DEFAULT 0, dm double precision DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_extent(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: geomfield - Aggregate function that returns the bounding box of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_exteriorring(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_polygon - Returns a LineString representing the exterior ring of a Polygon.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_filterbym(</code></b><i>USER-DEFINED, double precision, double precision, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, min, max = null, returnM = false - Removes vertices based on their M value</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision DEFAULT NULL::double precision, boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_findextent(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>box2d</i>
</td>
</tr><tr>
<td>
  <b><code>st_findextent(</code></b><i>text, text</i><b><code>)</code> → </b> <i>box2d</i>
</td>
</tr><tr>
<td>
  <b><code>st_flipcoordinates(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Returns a version of a geometry with X and Y axis flipped.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_force2d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Force the geometries into a &quot;2-dimensional mode&quot;.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_force3d(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, Zvalue = 0.0 - Force the geometries into XYZ mode. This is an alias for ST_Force3DZ.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, zvalue double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_force3dm(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, Mvalue = 0.0 - Force the geometries into XYM mode.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, mvalue double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_force3dz(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, Zvalue = 0.0 - Force the geometries into XYZ mode.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, zvalue double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_force4d(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, Zvalue = 0.0, Mvalue = 0.0 - Force the geometries into XYZM mode.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, zvalue double precision DEFAULT 0.0, mvalue double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcecollection(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Convert the geometry into a GEOMETRYCOLLECTION.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcecurve(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g - Upcast a geometry into its curved type, if applicable.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcepolygonccw(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Orients all exterior rings counter-clockwise and all interior rings clockwise.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcepolygoncw(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Orients all exterior rings clockwise and all interior rings counter-clockwise.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcerhr(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g - Force the orientation of the vertices in a polygon to follow the Right-Hand-Rule.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcesfs(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Force the geometries to use SFS 1.1 geometry types only.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_forcesfs(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, version - Force the geometries to use SFS 1.1 geometry types only.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, version text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_frechetdistance(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2, densifyFrac = -1 - Returns the Fréchet distance between two geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision DEFAULT '-1'::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_fromflatgeobuf(</code></b><i>anyelement, bytea</i><b><code>)</code> → </b> <i>anyelement</i>
</td>
</tr><tr>
<td>
  <b><code>st_fromflatgeobuftotable(</code></b><i>text, text, bytea</i><b><code>)</code> → </b> <i>void</i>
</td>
</tr><tr>
<td>
  <b><code>st_generatepoints(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g, npoints - Generates random points contained in a Polygon or MultiPolygon.</p>  
  <p class="pgdoc_args">Argument names: <i>area geometry, npoints integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_generatepoints(</code></b><i>USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g, npoints, seed - Generates random points contained in a Polygon or MultiPolygon.</p>  
  <p class="pgdoc_args">Argument names: <i>area geometry, npoints integer, seed integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geogfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geography</i>
</td>
</tr><tr>
<td>
  <b><code>st_geogfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geography</i>
</td>
</tr><tr>
<td>
  <b><code>st_geographyfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geography</i>
</td>
</tr><tr>
<td>
  <b><code>st_geohash(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom geometry, maxchars integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geohash(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geog geography, maxchars integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geomcollfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomcollfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomcollfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomcollfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geometricmedian(</code></b><i>USER-DEFINED, double precision, integer, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, tolerance = NULL, max_iter = 10000, fail_if_not_converged = false - Returns the geometric median of a MultiPoint.</p>  
  <p class="pgdoc_args">Argument names: <i>g geometry, tolerance double precision DEFAULT NULL::double precision, max_iter integer DEFAULT 10000, fail_if_not_converged boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geometryfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geometryfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geometryn(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, n - Return an element of a geometry collection.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geometrytype(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: g1 - Returns the SQL-MM type of a geometry as text.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geomfromewkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromewkt(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromgeohash(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>text, integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_geomfromgeojson(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromgeojson(</code></b><i>json</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromgeojson(</code></b><i>jsonb</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromgml(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromgml(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromkml(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromtwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_geomfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_gmltosql(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_gmltosql(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_hasarc(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: geomA - Tests if a geometry contains a circular arc</p>  
  <p class="pgdoc_args">Argument names: <i>geometry geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_hausdorffdistance(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the Hausdorff distance between two geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_hausdorffdistance(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2, densifyFrac - Returns the Hausdorff distance between two geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_hexagon(</code></b><i>double precision, integer, integer, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: size, cell_i, cell_j, origin - Returns a single hexagon, using the provided edge size and cell coordinate within the hexagon grid space.</p>  
  <p class="pgdoc_args">Argument names: <i>size double precision, cell_i integer, cell_j integer, origin geometry DEFAULT '010100000000000000000000000000000000000000'::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_hexagongrid(</code></b><i>double precision, USER-DEFINED, USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">args: size, bounds - Returns a set of hexagons and cell indices that completely cover the bounds of the geometry argument.</p>  
  <p class="pgdoc_args">Argument names: <i>size double precision, bounds geometry, OUT geom geometry, OUT i integer, OUT j integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_interiorringn(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_polygon, n - Returns the Nth interior ring (hole) of a Polygon.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_interpolatepoint(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: line, point - Returns the interpolated measure of a geometry closest to a point.</p>  
  <p class="pgdoc_args">Argument names: <i>line geometry, point geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_intersection(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, geomB, gridSize = -1 - Computes a geometry representing the shared portion of geometries A and B.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, gridsize double precision DEFAULT '-1'::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_intersection(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geography</i>
    <p class="pgdoc_comment">args: geogA, geogB - Computes a geometry representing the shared portion of geometries A and B.</p>  
  <p class="pgdoc_args">Argument names: <i>geography, geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_intersection(</code></b><i>text, text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_intersects(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_intersects(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geog1 geography, geog2 geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_intersects(</code></b><i>text, text</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>st_isclosed(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: g - Tests if a LineStringss start and end points are coincident. For a PolyhedralSurface tests if it is closed (volumetric).</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_iscollection(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: g - Tests if a geometry is a geometry collection type.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isempty(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: geomA - Tests if a geometry is empty.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_ispolygonccw(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: geom - Tests if Polygons have exterior rings oriented counter-clockwise and interior rings oriented clockwise.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_ispolygoncw(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: geom - Tests if Polygons have exterior rings oriented clockwise and interior rings oriented counter-clockwise.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isring(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: g - Tests if a LineString is closed and simple.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_issimple(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: geomA - Tests if a geometry has no points of self-intersection or self-tangency.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isvalid(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: g, flags - Tests if a geometry is well-formed in 2D.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isvalid(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: g - Tests if a geometry is well-formed in 2D.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isvaliddetail(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>valid_detail</i>
    <p class="pgdoc_comment">args: geom, flags - Returns a valid_detail row stating if a geometry is valid or if not a reason and a location.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, flags integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isvalidreason(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: geomA - Returns text stating if a geometry is valid, or a reason for invalidity.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isvalidreason(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: geomA, flags - Returns text stating if a geometry is valid, or a reason for invalidity.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_isvalidtrajectory(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
    <p class="pgdoc_comment">args: line - Tests if the geometry is a valid trajectory.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_length(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_2dlinestring - Returns the 2D length of a linear geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_length(</code></b><i>USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geog, use_spheroid=true - Returns the 2D length of a linear geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geog geography, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_length(</code></b><i>text</i><b><code>)</code> → </b> <i>float8</i>
</td>
</tr><tr>
<td>
  <b><code>st_length2d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_2dlinestring - Returns the 2D length of a linear geometry. Alias for ST_Length</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_length2dspheroid(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>geometry, spheroid</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_lengthspheroid(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_geometry, a_spheroid - Returns the 2D or 3D length/perimeter of a lon/lat geometry on a spheroid.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, spheroid</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linecrossingdirection(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>line1 geometry, line2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linefromencodedpolyline(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>txtin text, nprecision integer DEFAULT 5</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linefrommultipoint(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: aMultiPoint - Creates a LineString from a MultiPoint geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linefromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_linefromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_linefromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_linefromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_lineinterpolatepoint(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_linestring, a_fraction - Returns a point interpolated along a line at a fractional location.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_lineinterpolatepoints(</code></b><i>USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_linestring, a_fraction, repeat - Returns points interpolated along a line at a fractional interval.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, repeat boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linelocatepoint(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_linestring, a_point - Returns the fractional location of the closest point on a line to a point.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linemerge(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: amultilinestring - Return the lines formed by sewing together a MultiLineString.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linestringfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_linestringfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_linesubstring(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_linestring, startfraction, endfraction - Returns the part of a line between two fractional locations.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_linetocurve(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomANoncircular - Converts a linear geometry to a curved geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_locatealong(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom_with_measure, measure, offset = 0 - Returns the point(s) on a geometry that match a measure value.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry geometry, measure double precision, leftrightoffset double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_locatebetween(</code></b><i>USER-DEFINED, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, measure_start, measure_end, offset = 0 - Returns the portions of a geometry that match a measure range.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry geometry, frommeasure double precision, tomeasure double precision, leftrightoffset double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_locatebetweenelevations(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, elevation_start, elevation_end - Returns the portions of a geometry that lie in an elevation (Z) range.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry geometry, fromelevation double precision, toelevation double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_longestline(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 2D longest line between two geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_m(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_point - Returns the M coordinate of a Point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makebox2d(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>box2d</i>
    <p class="pgdoc_comment">args: pointLowLeft, pointUpRight - Creates a BOX2D defined by two 2D point geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makeenvelope(</code></b><i>double precision, double precision, double precision, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: xmin, ymin, xmax, ymax, srid=unknown - Creates a rectangular Polygon from minimum and maximum coordinates.</p>  
  <p class="pgdoc_args">Argument names: <i>double precision, double precision, double precision, double precision, integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makeline(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geoms_array - Creates a LineString from Point, MultiPoint, or LineString geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makeline(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom1, geom2 - Creates a LineString from Point, MultiPoint, or LineString geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makeline(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geoms - Creates a LineString from Point, MultiPoint, or LineString geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makepoint(</code></b><i>double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y - Creates a 2D, 3DZ or 4D Point.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_makepoint(</code></b><i>double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y, z - Creates a 2D, 3DZ or 4D Point.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_makepoint(</code></b><i>double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y, z, m - Creates a 2D, 3DZ or 4D Point.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_makepointm(</code></b><i>double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y, m - Creates a Point from X, Y and M values.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_makepolygon(</code></b><i>USER-DEFINED, ARRAY</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: outerlinestring, interiorlinestrings - Creates a Polygon from a shell and optional list of holes.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makepolygon(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: linestring - Creates a Polygon from a shell and optional list of holes.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makevalid(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: input - Attempts to make an invalid geometry valid without losing vertices.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_makevalid(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: input, params - Attempts to make an invalid geometry valid without losing vertices.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, params text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_maxdistance(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 2D largest distance between two geometries in projected units.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_maximuminscribedcircle(</code></b><i>USER-DEFINED, USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">args: geom - Computes the largest circle that is fully contained within a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, OUT center geometry, OUT nearest geometry, OUT radius double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_memcollect(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_memsize(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: geomA - Returns the amount of memory space a geometry takes.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_memunion(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomfield - Aggregate function which unions geometries in a memory-efficent but slower way</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_minimumboundingcircle(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, num_segs_per_qt_circ=48 - Returns the smallest circle polygon that contains a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>inputgeom geometry, segs_per_quarter integer DEFAULT 48</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_minimumboundingradius(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">args: geom - Returns the center point and radius of the smallest circle that contains a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, OUT center geometry, OUT radius double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_minimumclearance(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g - Returns the minimum clearance of a geometry, a measure of a geometrys robustness.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_minimumclearanceline(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g - Returns the two-point LineString spanning a geometrys minimum clearance.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_mlinefromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mlinefromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mlinefromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mlinefromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpointfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpointfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpointfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpointfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpolyfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpolyfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpolyfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_mpolyfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multi(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Return the geometry as a MULTI* geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_multilinefromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multilinestringfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multilinestringfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipointfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipointfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipointfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipolyfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipolyfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipolygonfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_multipolygonfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_ndims(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int2</i>
    <p class="pgdoc_comment">args: g1 - Returns the coordinate dimension of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_node(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Nodes a collection of lines.</p>  
  <p class="pgdoc_args">Argument names: <i>g geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_normalize(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Return the geometry in its canonical form.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_npoints(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: g1 - Returns the number of points (vertices) in a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_nrings(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: geomA - Returns the number of rings in a polygonal geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_numgeometries(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: geom - Returns the number of elements in a geometry collection.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_numinteriorring(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_polygon - Returns the number of interior rings (holes) of a Polygon. Aias for ST_NumInteriorRings</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_numinteriorrings(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: a_polygon - Returns the number of interior rings (holes) of a Polygon.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_numpatches(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: g1 - Return the number of faces on a Polyhedral Surface. Will return null for non-polyhedral geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_numpoints(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: g1 - Returns the number of points in a LineString or CircularString.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_offsetcurve(</code></b><i>USER-DEFINED, double precision, text</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: line, signed_distance, style_parameters=' - Returns an offset line at a given distance and side from an input line.</p>  
  <p class="pgdoc_args">Argument names: <i>line geometry, distance double precision, params text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_orderingequals(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_orientedenvelope(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Returns a minimum-area rectangle containing a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_overlaps(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_patchn(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, n - Returns the Nth geometry (face) of a PolyhedralSurface.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_perimeter(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: g1 - Returns the length of the boundary of a polygonal geometry or geography.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_perimeter(</code></b><i>USER-DEFINED, boolean</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geog, use_spheroid=true - Returns the length of the boundary of a polygonal geometry or geography.</p>  
  <p class="pgdoc_args">Argument names: <i>geog geography, use_spheroid boolean DEFAULT true</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_perimeter2d(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: geomA - Returns the 2D perimeter of a polygonal geometry. Alias for ST_Perimeter.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_point(</code></b><i>double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y - Creates a Point with the given coordinate values. Alias for ST_MakePoint.</p>  
</td>
</tr><tr>
<td>
  <b><code>st_point(</code></b><i>double precision, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y, srid=unknown - Creates a Point with the given coordinate values. Alias for ST_MakePoint.</p>  
  <p class="pgdoc_args">Argument names: <i>double precision, double precision, srid integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointfromgeohash(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>text, integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_pointfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_pointfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_pointfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_pointinsidecircle(</code></b><i>USER-DEFINED, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointm(</code></b><i>double precision, double precision, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>xcoordinate double precision, ycoordinate double precision, mcoordinate double precision, srid integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointn(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: a_linestring, n - Returns the Nth point in the first LineString or circular LineString in a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointonsurface(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1 - Computes a point guaranteed to lie in a polygon, or on a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_points(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Returns a MultiPoint containing the coordinates of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointz(</code></b><i>double precision, double precision, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y, m, srid=unknown - Creates a Point with the given coordinate and SRID values.</p>  
  <p class="pgdoc_args">Argument names: <i>xcoordinate double precision, ycoordinate double precision, zcoordinate double precision, srid integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_pointzm(</code></b><i>double precision, double precision, double precision, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: x, y, z, m, srid=unknown - Creates a Point with the given coordinate and SRID values.</p>  
  <p class="pgdoc_args">Argument names: <i>xcoordinate double precision, ycoordinate double precision, zcoordinate double precision, mcoordinate double precision, srid integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_polyfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polyfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polyfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polyfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polygon(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: lineString, srid - Creates a Polygon from a LineString with a specified SRID.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_polygonfromtext(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polygonfromtext(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polygonfromwkb(</code></b><i>bytea, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polygonfromwkb(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_polygonize(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom_array - Computes a collection of polygons formed from the linework of a set of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_polygonize(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomfield - Computes a collection of polygons formed from the linework of a set of geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_project(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geography</i>
    <p class="pgdoc_comment">args: g1, distance, azimuth - Returns a point projected from a start point by a distance and bearing (azimuth).</p>  
  <p class="pgdoc_args">Argument names: <i>geog geography, distance double precision, azimuth double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_quantizecoordinates(</code></b><i>USER-DEFINED, integer, integer, integer, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g, prec_x, prec_y, prec_z, prec_m - Sets least significant bits of coordinates to zero</p>  
  <p class="pgdoc_args">Argument names: <i>g geometry, prec_x integer, prec_y integer DEFAULT NULL::integer, prec_z integer DEFAULT NULL::integer, prec_m integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_reduceprecision(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g, gridsize - Returns a valid geometry with points rounded to a grid tolerance.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, gridsize double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_relate(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_relate(</code></b><i>USER-DEFINED, USER-DEFINED, integer</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_relate(</code></b><i>USER-DEFINED, USER-DEFINED, text</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_relatematch(</code></b><i>text, text</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>st_removepoint(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: linestring, offset - Remove a point from a linestring.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_removerepeatedpoints(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, tolerance - Returns a version of the given geometry with duplicated points removed.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, tolerance double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_reverse(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1 - Return the geometry with vertex order reversed.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_rotate(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, rotRadians - Rotates a geometry about an origin point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_rotate(</code></b><i>USER-DEFINED, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, rotRadians, x0, y0 - Rotates a geometry about an origin point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_rotate(</code></b><i>USER-DEFINED, double precision, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, rotRadians, pointOrigin - Rotates a geometry about an origin point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_rotatex(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, rotRadians - Rotates a geometry about the X axis.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_rotatey(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, rotRadians - Rotates a geometry about the Y axis.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_rotatez(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, rotRadians - Rotates a geometry about the Z axis.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_scale(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, factor - Scales a geometry by given factors.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_scale(</code></b><i>USER-DEFINED, USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, factor, origin - Scales a geometry by given factors.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry, origin geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_scale(</code></b><i>USER-DEFINED, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, XFactor, YFactor, ZFactor - Scales a geometry by given factors.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_scale(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, XFactor, YFactor - Scales a geometry by given factors.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_scroll(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: linestring, point - Change start point of a closed LineString.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_segmentize(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, max_segment_length - Return a modified geometry/geography having no segment longer than the given distance.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_segmentize(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geography</i>
    <p class="pgdoc_comment">args: geog, max_segment_length - Return a modified geometry/geography having no segment longer than the given distance.</p>  
  <p class="pgdoc_args">Argument names: <i>geog geography, max_segment_length double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_seteffectivearea(</code></b><i>USER-DEFINED, double precision, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, threshold = 0, set_area = 1 - Sets the effective area for each vertex, using the Visvalingam-Whyatt algorithm.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision DEFAULT '-1'::integer, integer DEFAULT 1</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_setpoint(</code></b><i>USER-DEFINED, integer, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: linestring, zerobasedposition, point - Replace point of a linestring with a given point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer, geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_setsrid(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, srid - Set the SRID on a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, srid integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_setsrid(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geography</i>
  <p class="pgdoc_args">Argument names: <i>geog geography, srid integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_sharedpaths(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: lineal1, lineal2 - Returns a collection containing paths shared by the two input linestrings/multilinestrings.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_shiftlongitude(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom - Shifts the longitude coordinates of a geometry between -180..180 and 0..360.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_shortestline(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Returns the 2D shortest line between two geometries</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_simplify(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_simplify(</code></b><i>USER-DEFINED, double precision, boolean</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, tolerance, preserveCollapsed - Returns a simplified version of a geometry, using the Douglas-Peucker algorithm.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, boolean</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_simplifypreservetopology(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, tolerance - Returns a simplified and valid version of a geometry, using the Douglas-Peucker algorithm.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_simplifyvw(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, tolerance - Returns a simplified version of a geometry, using the Visvalingam-Whyatt algorithm</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_snap(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: input, reference, tolerance - Snap segments and vertices of input geometry to vertices of a reference geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_snaptogrid(</code></b><i>USER-DEFINED, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, originX, originY, sizeX, sizeY - Snap all points of the input geometry to a regular grid.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_snaptogrid(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, sizeX, sizeY - Snap all points of the input geometry to a regular grid.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_snaptogrid(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, size - Snap all points of the input geometry to a regular grid.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_snaptogrid(</code></b><i>USER-DEFINED, USER-DEFINED, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, pointOrigin, sizeX, sizeY, sizeZ, sizeM - Snap all points of the input geometry to a regular grid.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, double precision, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_split(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: input, blade - Returns a collection of geometries created by splitting a geometry by another geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_square(</code></b><i>double precision, integer, integer, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: size, cell_i, cell_j, origin - Returns a single square, using the provided edge size and cell coordinate within the square grid space.</p>  
  <p class="pgdoc_args">Argument names: <i>size double precision, cell_i integer, cell_j integer, origin geometry DEFAULT '010100000000000000000000000000000000000000'::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_squaregrid(</code></b><i>double precision, USER-DEFINED, USER-DEFINED, integer, integer</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">args: size, bounds - Returns a set of grid squares and cell indices that completely cover the bounds of the geometry argument.</p>  
  <p class="pgdoc_args">Argument names: <i>size double precision, bounds geometry, OUT geom geometry, OUT i integer, OUT j integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_srid(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: g1 - Returns the spatial reference identifier for a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_srid(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>geog geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_startpoint(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA - Returns the first point of a LineString.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_subdivide(</code></b><i>USER-DEFINED, integer, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, max_vertices=256, gridSize = -1 - Computes a rectilinear subdivision of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, maxvertices integer DEFAULT 256, gridsize double precision DEFAULT '-1.0'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_summary(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: g - Returns a text summary of the contents of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_summary(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: g - Returns a text summary of the contents of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geography</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_swapordinates(</code></b><i>USER-DEFINED, cstring</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, ords - Returns a version of the given geometry with given ordinate values swapped.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, ords cstring</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_symdifference(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, geomB, gridSize = -1 - Computes a geometry representing the portions of geometries A and B that do not intersect.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, gridsize double precision DEFAULT '-1.0'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_symmetricdifference(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_tileenvelope(</code></b><i>integer, integer, integer, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: tileZoom, tileX, tileY, bounds=SRID=3857;LINESTRING(-20037508.342789 -20037508.342789,20037508.342789 20037508.342789), margin=0.0 - Creates a rectangular Polygon in Web Mercator (SRID:3857) using the XYZ tile system.</p>  
  <p class="pgdoc_args">Argument names: <i>zoom integer, x integer, y integer, bounds geometry DEFAULT '0102000020110F00000200000093107C45F81B73C193107C45F81B73C193107C45F81B734193107C45F81B7341'::geometry, margin double precision DEFAULT 0.0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_touches(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transform(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, srid - Return a new geometry with coordinates transformed to a different spatial reference system.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transform(</code></b><i>USER-DEFINED, text</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, to_proj - Return a new geometry with coordinates transformed to a different spatial reference system.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, to_proj text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transform(</code></b><i>USER-DEFINED, text, text</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, from_proj, to_proj - Return a new geometry with coordinates transformed to a different spatial reference system.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, from_proj text, to_proj text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transform(</code></b><i>USER-DEFINED, text, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, from_proj, to_srid - Return a new geometry with coordinates transformed to a different spatial reference system.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, from_proj text, to_srid integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transform_resilient(</code></b><i>USER-DEFINED, integer, double precision</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>g geometry, srid integer, density double precision DEFAULT 0.05</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transform_to_utmzone(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_translate(</code></b><i>USER-DEFINED, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, deltax, deltay, deltaz - Translates a geometry by given offsets.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_translate(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, deltax, deltay - Translates a geometry by given offsets.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_transscale(</code></b><i>USER-DEFINED, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geomA, deltaX, deltaY, XFactor, YFactor - Translates and scales a geometry by given offsets and factors.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, double precision, double precision, double precision, double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_unaryunion(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, gridSize = -1 - Computes the union of the components of a single geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, gridsize double precision DEFAULT '-1.0'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_union(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2 - Computes a geometry representing the point-set union of the input geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_union(</code></b><i>USER-DEFINED, USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, g2, gridSize - Computes a geometry representing the point-set union of the input geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry, gridsize double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_union(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1_array - Computes a geometry representing the point-set union of the input geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_union(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1field - Computes a geometry representing the point-set union of the input geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_union(</code></b><i>USER-DEFINED, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1field, gridSize - Computes a geometry representing the point-set union of the input geometries.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry, gridsize double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_voronoilines(</code></b><i>USER-DEFINED, double precision, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, tolerance, extend_to - Returns the boundaries of the Voronoi diagram of the vertices of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>g1 geometry, tolerance double precision DEFAULT 0.0, extend_to geometry DEFAULT NULL::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_voronoipolygons(</code></b><i>USER-DEFINED, double precision, USER-DEFINED</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: g1, tolerance, extend_to - Returns the cells of the Voronoi diagram of the vertices of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>g1 geometry, tolerance double precision DEFAULT 0.0, extend_to geometry DEFAULT NULL::geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_within(</code></b><i>USER-DEFINED, USER-DEFINED</i><b><code>)</code> → </b> <i>bool</i>
  <p class="pgdoc_args">Argument names: <i>geom1 geometry, geom2 geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_wkbtosql(</code></b><i>bytea</i><b><code>)</code> → </b> <i>geometry</i>
  <p class="pgdoc_args">Argument names: <i>wkb bytea</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_wkttosql(</code></b><i>text</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>st_wrapx(</code></b><i>USER-DEFINED, double precision, double precision</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">args: geom, wrap, move - Wrap a geometry around an X value.</p>  
  <p class="pgdoc_args">Argument names: <i>geom geometry, wrap double precision, move double precision</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_x(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_point - Returns the X coordinate of a Point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_xmax(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: aGeomorBox2DorBox3D - Returns the X maxima of a 2D or 3D bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_xmin(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: aGeomorBox2DorBox3D - Returns the X minima of a 2D or 3D bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_y(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_point - Returns the Y coordinate of a Point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_ymax(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: aGeomorBox2DorBox3D - Returns the Y maxima of a 2D or 3D bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_ymin(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: aGeomorBox2DorBox3D - Returns the Y minima of a 2D or 3D bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_z(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: a_point - Returns the Z coordinate of a Point.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_zmax(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: aGeomorBox2DorBox3D - Returns the Z maxima of a 2D or 3D bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_zmflag(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>int2</i>
    <p class="pgdoc_comment">args: geomA - Returns a code indicating the ZM coordinate dimension of a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>st_zmin(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>float8</i>
    <p class="pgdoc_comment">args: aGeomorBox2DorBox3D - Returns the Z minima of a 2D or 3D bounding box or a geometry.</p>  
  <p class="pgdoc_args">Argument names: <i>box3d</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_abbrev_minscore(</code></b><i>text, text, text, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>abbrev text, name text, lexlabel text DEFAULT ''::text, old_score text DEFAULT ''::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_abbrev_regex(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>abbrev text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_geohash_decode(</code></b><i>text, boolean</i><b><code>)</code> → </b> <i>_float8</i>
  <p class="pgdoc_args">Argument names: <i>code text, witherror boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_geohash_encode(</code></b><i>double precision, double precision, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Decodes classic Geohash (of Niemeyer 2008) to latitude and longitude, optionally adding error to the array.</p>  
  <p class="pgdoc_args">Argument names: <i>latitude double precision, longitude double precision, code_size integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_geohash_encode(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Wrap for str_geohash_encode() with text GeoURI input.</p>  
  <p class="pgdoc_args">Argument names: <i>latlon text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_geohash_encode(</code></b><i>ARRAY, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Wrap for str_geohash_encode() with array input.</p>  
  <p class="pgdoc_args">Argument names: <i>latlon double precision[], code_size integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_geouri_decode(</code></b><i>text</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">Decodes standard GeoURI of latitude and longitude into float array.</p>  
  <p class="pgdoc_args">Argument names: <i>uri text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_decode_box(</code></b><i>text, integer, jsonb, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">Decodes string of a Generalized Geohash into a bounding Box that matches it. Returns a four-element array: [minlat, minlon, maxlat, maxlon]. Algorithm adapted from https://github.com/ppKrauss/node-geohash/blob/master/main.js</p>  
  <p class="pgdoc_args">Argument names: <i>code text, code_digit_bits integer DEFAULT 5, code_digits_lookup jsonb DEFAULT '{&quot;0&quot;: 0, &quot;1&quot;: 1, &quot;2&quot;: 2, &quot;3&quot;: 3, &quot;4&quot;: 4, &quot;5&quot;: 5, &quot;6&quot;: 6, &quot;7&quot;: 7, &quot;8&quot;: 8, &quot;9&quot;: 9, &quot;b&quot;: 10, &quot;c&quot;: 11, &quot;d&quot;: 12, &quot;e&quot;: 13, &quot;f&quot;: 14, &quot;g&quot;: 15, &quot;h&quot;: 16, &quot;j&quot;: 17, &quot;k&quot;: 18, &quot;m&quot;: 19, &quot;n&quot;: 20, &quot;p&quot;: 21, &quot;q&quot;: 22, &quot;r&quot;: 23, &quot;s&quot;: 24, &quot;t&quot;: 25, &quot;u&quot;: 26, &quot;v&quot;: 27, &quot;w&quot;: 28, &quot;x&quot;: 29, &quot;y&quot;: 30, &quot;z&quot;: 31}'::jsonb, min_x double precision DEFAULT '-90'::numeric, min_y double precision DEFAULT '-180'::numeric, max_x double precision DEFAULT '90'::numeric, max_y double precision DEFAULT '180'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_decode_box(</code></b><i>text, integer, jsonb, ARRAY</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">Wrap for str_ggeohash_decode_box(...,float,float,float,float).</p>  
  <p class="pgdoc_args">Argument names: <i>code text, code_digit_bits integer, code_digits_lookup jsonb, bbox double precision[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_decode_box2(</code></b><i>bit varying, double precision, double precision, double precision, double precision, boolean</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">Decodes string of a Generalized Geohash into a bounding Box that matches it. Returns a four-element array: [minlat, minlon, maxlat, maxlon]. Algorithm adapted from https://github.com/ppKrauss/node-geohash/blob/master/main.js</p>  
  <p class="pgdoc_args">Argument names: <i>code bit varying, min_x double precision DEFAULT '-90'::numeric, min_y double precision DEFAULT '-180'::numeric, max_x double precision DEFAULT '90'::numeric, max_y double precision DEFAULT '180'::numeric, lonlat boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_decode_box2(</code></b><i>bit varying, ARRAY, boolean</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">Wrap for str_ggeohash_decode_box(...,float,float,float,float).</p>  
  <p class="pgdoc_args">Argument names: <i>code bit varying, bbox double precision[], lonlat boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_draw_cell_bybox(</code></b><i>ARRAY, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">Draws a square-cell from BBOX.</p>  
  <p class="pgdoc_args">Argument names: <i>b double precision[], p_translate boolean DEFAULT false, p_srid integer DEFAULT 4326</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_draw_cell_bycenter(</code></b><i>integer, integer, integer, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">Draws a square-cell centered on the requested point, with requested radius (half side) and optional translation and SRID.</p>  
  <p class="pgdoc_args">Argument names: <i>cx integer, cy integer, r integer, p_translate boolean DEFAULT false, p_srid integer DEFAULT 4326</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_encode(</code></b><i>double precision, double precision, integer, integer, text, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Encondes LatLon WGS84 as Generalized Geohash. Algorithm adapted from https://github.com/ppKrauss/node-geohash/blob/master/main.js</p>  
  <p class="pgdoc_args">Argument names: <i>x double precision, y double precision, code_size integer DEFAULT NULL::integer, code_digit_bits integer DEFAULT 5, code_digits_alphabet text DEFAULT '0123456789BCDFGHJKLMNPQRSTUVWXYZ'::text, min_x double precision DEFAULT '-90'::numeric, min_y double precision DEFAULT '-180'::numeric, max_x double precision DEFAULT '90'::numeric, max_y double precision DEFAULT '180'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_encode(</code></b><i>double precision, double precision, integer, integer, text, ARRAY</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Wrap for str_ggeohash_encode(...,float,float,float,float).</p>  
  <p class="pgdoc_args">Argument names: <i>x double precision, y double precision, code_size integer, code_digit_bits integer, code_digits_alphabet text, bbox double precision[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_encode2(</code></b><i>double precision, double precision, integer, integer, text, double precision, double precision, double precision, double precision</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>x double precision, y double precision, code_size integer DEFAULT NULL::integer, code_digit_bits integer DEFAULT 5, code_digits_alphabet text DEFAULT '0123456789BCDFGHJKLMNPQRSTUVWXYZ'::text, min_x double precision DEFAULT '-90'::numeric, min_y double precision DEFAULT '-180'::numeric, max_x double precision DEFAULT '90'::numeric, max_y double precision DEFAULT '180'::numeric</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_encode2(</code></b><i>double precision, double precision, integer, integer, text, ARRAY</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>x double precision, y double precision, code_size integer, code_digit_bits integer, code_digits_alphabet text, bbox double precision[]</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_encode3(</code></b><i>double precision, double precision, double precision, double precision, double precision, double precision, integer, boolean</i><b><code>)</code> → </b> <i>varbit</i>
  <p class="pgdoc_args">Argument names: <i>x double precision, y double precision, min_x double precision DEFAULT '-90'::numeric, min_y double precision DEFAULT '-180'::numeric, max_x double precision DEFAULT '90'::numeric, max_y double precision DEFAULT '180'::numeric, bit_length integer DEFAULT 40, lonlat boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_encode3(</code></b><i>double precision, double precision, ARRAY, integer, boolean</i><b><code>)</code> → </b> <i>varbit</i>
  <p class="pgdoc_args">Argument names: <i>x double precision, y double precision, bbox double precision[], bit_length integer, lonlat boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_uv_decode_box(</code></b><i>text, integer, jsonb</i><b><code>)</code> → </b> <i>_float8</i>
    <p class="pgdoc_comment">Wrap for str_ggeohash_decode_box(), returning normalized UV coordinates.</p>  
  <p class="pgdoc_args">Argument names: <i>code text, code_digit_bits integer DEFAULT 5, code_digits_lookup jsonb DEFAULT '{&quot;0&quot;: 0, &quot;1&quot;: 1, &quot;2&quot;: 2, &quot;3&quot;: 3, &quot;4&quot;: 4, &quot;5&quot;: 5, &quot;6&quot;: 6, &quot;7&quot;: 7, &quot;8&quot;: 8, &quot;9&quot;: 9, &quot;b&quot;: 10, &quot;c&quot;: 11, &quot;d&quot;: 12, &quot;f&quot;: 13, &quot;g&quot;: 14, &quot;h&quot;: 15, &quot;j&quot;: 16, &quot;k&quot;: 17, &quot;l&quot;: 18, &quot;m&quot;: 19, &quot;n&quot;: 20, &quot;p&quot;: 21, &quot;q&quot;: 22, &quot;r&quot;: 23, &quot;s&quot;: 24, &quot;t&quot;: 25, &quot;u&quot;: 26, &quot;v&quot;: 27, &quot;w&quot;: 28, &quot;x&quot;: 29, &quot;y&quot;: 30, &quot;z&quot;: 31}'::jsonb</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_ggeohash_uv_encode(</code></b><i>double precision, double precision, integer, integer, text</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Wrap for str_ggeohash_encode() with normalized UV coordinates.</p>  
  <p class="pgdoc_args">Argument names: <i>u double precision, v double precision, code_size integer DEFAULT NULL::integer, code_digit_bits integer DEFAULT 5, code_digits_alphabet text DEFAULT '0123456789BCDFGHJKLMNPQRSTUVWXYZ'::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_to_normalized_unicode(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>str text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>str_urldecode(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>stragg_prefix(</code></b><i>text, ARRAY, text</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>prefix text, s text[], sep text DEFAULT ','::text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>text(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>to_bigint(</code></b><i>text</i><b><code>)</code> → </b> <i>int8</i>
  <p class="pgdoc_args">Argument names: <i>str text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>to_hex(</code></b><i>ARRAY, integer</i><b><code>)</code> → </b> <i>_text</i>
  <p class="pgdoc_args">Argument names: <i>p_x bigint[], p_fill_zeros integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>to_integer(</code></b><i>text</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>str text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>trunc(</code></b><i>double precision, text, integer</i><b><code>)</code> → </b> <i>float8</i>
  <p class="pgdoc_args">Argument names: <i>x double precision, xtype text, xdigits integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>trunc_bin(</code></b><i>bigint, integer</i><b><code>)</code> → </b> <i>int8</i>
  <p class="pgdoc_args">Argument names: <i>x bigint, bits integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>unaccent(</code></b><i>regdictionary, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>unaccent(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>unaccent_init(</code></b><i>internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>unaccent_lexize(</code></b><i>internal, internal, internal, internal</i><b><code>)</code> → </b> <i>internal</i>
</td>
</tr><tr>
<td>
  <b><code>unlockrows(</code></b><i>text</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">args: auth_token - Removes all locks held by an authorization token.</p>  
</td>
</tr><tr>
<td>
  <b><code>unnest_2d_1d(</code></b><i>anyarray, anyarray</i><b><code>)</code> → </b> <i>anyarray</i>
  <p class="pgdoc_args">Argument names: <i>anyarray, OUT a anyarray</i></p>  
</td>
</tr><tr>
<td>
  <b><code>updategeometrysrid(</code></b><i>character varying, character varying, character varying, character varying, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: catalog_name, schema_name, table_name, column_name, srid - Updates the SRID of all features in a geometry column, and the table metadata.</p>  
  <p class="pgdoc_args">Argument names: <i>catalogn_name character varying, schema_name character varying, table_name character varying, column_name character varying, new_srid_in integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>updategeometrysrid(</code></b><i>character varying, character varying, character varying, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: schema_name, table_name, column_name, srid - Updates the SRID of all features in a geometry column, and the table metadata.</p>  
</td>
</tr><tr>
<td>
  <b><code>updategeometrysrid(</code></b><i>character varying, character varying, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">args: table_name, column_name, srid - Updates the SRID of all features in a geometry column, and the table metadata.</p>  
</td>
</tr><tr>
<td>
  <b><code>utmgrid_from4326(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>_int4</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>utmgrid_from4326_coverlabels(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>_text</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry, p_samples integer DEFAULT 1000</i></p>  
</td>
</tr><tr>
<td>
  <b><code>utmgrid_from4326_label(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>utmzone_from4326(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>_int4</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>utmzone_from4326_label(</code></b><i>USER-DEFINED</i><b><code>)</code> → </b> <i>text</i>
  <p class="pgdoc_args">Argument names: <i>p_geom geometry</i></p>  
</td>
</tr><tr>
<td>
  <b><code>varbit_to_int(</code></b><i>bit varying, integer</i><b><code>)</code> → </b> <i>int4</i>
  <p class="pgdoc_args">Argument names: <i>b bit varying, blen integer DEFAULT NULL::integer</i></p>  
</td>
</tr><tr>
<td>
  <b><code>vbit_to_baseh(</code></b><i>bit varying, integer, integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Encodes varbit (string of bits) into Base4h, Base8h, Base16h or Base32. See http://osm.codes/_foundations/art1.pdf</p>  
  <p class="pgdoc_args">Argument names: <i>p_val bit varying, p_base integer DEFAULT 4, p_size integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>volat_file_write(</code></b><i>text, text, text, boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Do lazy coalesce. To use in a &quot;only write when null&quot; condiction of COALESCE(x,volat_file_write()).</p>  
  <p class="pgdoc_args">Argument names: <i>file text, fcontent text, msg text DEFAULT 'Ok'::text, append boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>write_geojsonb_features(</code></b><i>text, text, text, text, ARRAY, text, integer, integer, integer, text, text, boolean</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">run file_write() dynamically to save specified relation as GeoJSONb FeatureCollection.</p>  
  <p class="pgdoc_args">Argument names: <i>sql_tablename text, p_file text, sql_geom text DEFAULT 't1.geom'::text, p_cols text DEFAULT NULL::text, p_cols_orderby text[] DEFAULT NULL::text[], col_id text DEFAULT NULL::text, p_pretty_opt integer DEFAULT 0, p_decimals integer DEFAULT 6, p_options integer DEFAULT 0, p_name text DEFAULT NULL::text, p_title text DEFAULT NULL::text, p_id_as_int boolean DEFAULT false</i></p>  
</td>
</tr><tr>
<td>
  <b><code>xml_encode_special_chars(</code></b><i>text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xml_pretty(</code></b><i>xml, integer</i><b><code>)</code> → </b> <i>xml</i>
  <p class="pgdoc_args">Argument names: <i>x xml, mode integer DEFAULT 0</i></p>  
</td>
</tr><tr>
<td>
  <b><code>xml_to_dec(</code></b><i>text</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>xml_unescape(</code></b><i>xml</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xml_valid(</code></b><i>text</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_bool(</code></b><i>text, text</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_list(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_list(</code></b><i>text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_nodeset(</code></b><i>text, text, text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_nodeset(</code></b><i>text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_nodeset(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_number(</code></b><i>text, text</i><b><code>)</code> → </b> <i>float4</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_string(</code></b><i>text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xpath_table(</code></b><i>text, text, text, text, text</i><b><code>)</code> → </b> <i>record</i>
</td>
</tr><tr>
<td>
  <b><code>xslt_process(</code></b><i>text, text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xslt_process(</code></b><i>text, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>yaml_to_jsonb(</code></b><i>text</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>p_yaml text</i></p>  
</td>
</tr><tr>
<td>
  <b><code>yamlfile_to_jsonb(</code></b><i>text</i><b><code>)</code> → </b> <i>jsonb</i>
  <p class="pgdoc_args">Argument names: <i>file text</i></p>  
</td>
</tr>
</table>