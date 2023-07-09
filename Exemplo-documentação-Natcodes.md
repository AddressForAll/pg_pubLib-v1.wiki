Ver originais em https://github.com/osm-codes/NaturalCodes/blob/main/src/step01def-lib_NatCod.sql

```sql
DELETE FROM pgdoc.selected_docs
;
WITH pubf AS (
  SELECT * 
  FROM pgdoc.doc_UDF_show_simplelines_asXHTML('natcod','')
  WHERE j->>'language' IN ('sql', 'plpgsql', 'plpython3u') AND j->>'prokind' IN ('func', 'agg')
)
INSERT INTO pgdoc.selected_docs
    SELECT 'natcod.md', 'converters', *
    FROM pubf WHERE j->>'name' ~* '_to_'
  UNION ALL
    SELECT 'natcod.md', 'other', *
    FROM pubf WHERE not(j->>'name' ~* '_to_')
;
SELECT pgdoc.doc_UDF_showselected_asMD_file()
;
```
Falta detectar os exemplos! 

## Natcod notes

The `baseh_to_vbit()` and `vbit_to_baseh()` functions are the core encode/decode  [Base&nbsp;h](https://wiki.addressforall.org/doc/C%C3%B3digo_natural/Base_h) functions. `strbit_to_vbit()`  and other are helper funcions. `str_to_vbit()` and `vbit_to_str()` are "hub functions".

## converters
<table class="pgdoc_tab"><tr><td> Function / Description / Example </td></tr><tr>
                <td>
                  <b><code>b32_to_vbit(</code></b><i>text, text</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Fixed base code string (by its alphabet) to varbit. See standards at jinfo_term_constant(). Default alphabet is Geohash</p>  
                    <p class="pgdoc_args">Argument names: <i>p_val text, alphabet text DEFAULT '0123456789bcdefghjkmnpqrstuvwxyz'::text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>b32ghs_to_vbit(</code></b><i>text</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Classic Geohash base32 string to varbit. Algorithm based on strpos.</p>  
                    <p class="pgdoc_args">Argument names: <i>p_val text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>b32ghs_to_vbit_v2(</code></b><i>text</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Classic Geohash base32 string to varbit. Algorithm based on array of ascii</p>  
                    <p class="pgdoc_args">Argument names: <i>p_val text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>b32nvu_to_vbit(</code></b><i>text</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">base32 No-Vogal except U, string to varbit. Algorithm based on strpos.</p>  
                    <p class="pgdoc_args">Argument names: <i>p_val text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>baseh_to_vbit(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_args">Argument names: <i>p_val text, p_base integer DEFAULT 4</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>hbig_to_str(</code></b><i>bigint, text</i><b><code>)</code> → </b> <i>text</i>
                    <p class="pgdoc_args">Argument names: <i>p_val bigint, p_base text DEFAULT '4h'::text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>hbig_to_vbit(</code></b><i>bigint, integer</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Converts hiherarchical Bigint (hbig), representing hidden-bit Natural Code, into varbit. Disregard most significant p bits</p>  
                    <p class="pgdoc_args">Argument names: <i>x bigint, p integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>hbig_to_vbit(</code></b><i>bigint</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Converts hiherarchical Bigint (hbig), representing hidden-bit Natural Code, into varbit.</p>  
                    <p class="pgdoc_args">Argument names: <i>x bigint</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>kbig_to_vbit(</code></b><i>bigint</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Converts left_copy hiherarchical Bigint (kbig), representing hidden-bit Natural Code, into varbit.</p>  
                    <p class="pgdoc_args">Argument names: <i>x bigint</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>kbiglen_to_vbit(</code></b><i>bigint, smallint</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_comment">Converts left_copy hiherarchical Bigint (kbig), representing hidden-bit Natural Code, into varbit.</p>  
                    <p class="pgdoc_args">Argument names: <i>x bigint, len smallint</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>str_to_vbit(</code></b><i>text, text</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_args">Argument names: <i>p_val text, p_base text DEFAULT '4h'::text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>strbit_to_vbit(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_args">Argument names: <i>b text, p_len integer DEFAULT NULL::integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_baseh(</code></b><i>bit varying, integer</i><b><code>)</code> → </b> <i>text</i>
                    <p class="pgdoc_comment">Converts bit string to text, using base2h, base4h, base8h or base16h. Uses letters &quot;G&quot; and &quot;H&quot; to sym44bolize non strandard bit strings (0 for44 bases44). Uses extended alphabet (with no letter I,O,U W or X) for base8h and base16h.</p>  
                    <p class="pgdoc_args">Argument names: <i>p_val bit varying, p_base integer DEFAULT 4</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_hbig(</code></b><i>bit varying</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_comment">Converts varbit into a Bigint representing hidden-bit (hb) Natural Code.</p>  
                    <p class="pgdoc_args">Argument names: <i>x bit varying</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_hbig(</code></b><i>bit varying, integer, integer</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_comment">Converts n::bit(p) || varbit into a Bigint representing hidden-bit (hb).</p>  
                    <p class="pgdoc_args">Argument names: <i>x bit varying, n integer, p integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_hbig(</code></b><i>bit varying, integer</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_comment">Converts (ISO 3166-1 numeric code)::bit(10) || varbit into a Bigint representing hidden-bit (hb).</p>  
                    <p class="pgdoc_args">Argument names: <i>x bit varying, n integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_hbig(</code></b><i>text</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_comment">A wrap for vbit_to_hbig(varbit).</p>  
                    <p class="pgdoc_args">Argument names: <i>p text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_kbig(</code></b><i>bit varying</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_comment">Perform a left-copy of varbit into a bigint, representing hidden-bit Natural Code with a K-Mark at right.</p>  
                    <p class="pgdoc_args">Argument names: <i>x bit varying</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_str(</code></b><i>bit varying, text</i><b><code>)</code> → </b> <i>text</i>
                    <p class="pgdoc_args">Argument names: <i>p_val bit varying, p_base text DEFAULT '4h'::text</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>vbit_to_strstd(</code></b><i>bit varying, text</i><b><code>)</code> → </b> <i>text</i>
                    <p class="pgdoc_comment">Converts bit string to text, using standard numeric bases (base4js, base32ghs, etc.).</p>  
                    <p class="pgdoc_args">Argument names: <i>p_val bit varying, p_base text DEFAULT '4js'::text</i></p>  
                </td>
              </tr>
</table>

## other
<table class="pgdoc_tab"><tr><td> Function / Description / Example </td></tr><tr>
                <td>
                  <b><code>bitlen_of(</code></b><i>bigint</i><b><code>)</code> → </b> <i>int4</i>
                    <p class="pgdoc_args">Argument names: <i>x bigint</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>generate_hb_series(</code></b><i>integer</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_args">Argument names: <i>bit_len integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>generate_vbit_series(</code></b><i>integer</i><b><code>)</code> → </b> <i>varbit</i>
                    <p class="pgdoc_args">Argument names: <i>bit_len integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>generatep_hb_series(</code></b><i>integer</i><b><code>)</code> → </b> <i>int8</i>
                    <p class="pgdoc_comment">Obtain a sequency of hidden-bit Natural Codes P set (fixed length), from zero to 2^bit_len-1.</p>  
                    <p class="pgdoc_args">Argument names: <i>bit_len integer</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>jinfo_term_constant(</code></b><b><code>)</code> → </b> <i>jsonb</i>
                </td>
              </tr><tr>
                <td>
                  <b><code>kbig_kposition(</code></b><i>bigint</i><b><code>)</code> → </b> <i>int2</i>
                    <p class="pgdoc_args">Argument names: <i>x bigint</i></p>  
                </td>
              </tr><tr>
                <td>
                  <b><code>num_base_decode(</code></b><i>text, integer, text</i><b><code>)</code> → </b> <i>numeric</i>
                    <p class="pgdoc_args">Argument names: <i>p_val text, p_base integer, p_alphabet text DEFAULT '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'::text</i></p>  
                </td>
              </tr>
</table>
