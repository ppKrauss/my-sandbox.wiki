Lembrete
```
  firstname  |  bestname   | freq  |  p  
-------------+-------------+-------+-----
 ABADIA      | ABADIA      |     3 | 100
 ABEL        | ABEL        |    17 | 100
 ABELARDO    | ABELARDO    |     7 | 100
 ABILIO      | ABÍLIO      |    22 | 100
 ABRAAO      | ABRAÃO      |    33 | 100
 ABRAAO      | ABRÃAO      |     1 |   3
 ABRAHAO     | ABRAHÃO     |    14 | 100
 ABRAO       | ABRÃO       |    11 | 100
 ABSALAO     | ABSALÃO     |     3 | 100
 ACACIA      | ACÁCIA      |     7 | 100
 ...
 JOANA       | JOANA       |    20 | 100
 JOAO        | JOÃO        |  6125 | 100
 JOAO        | JOAO        |    29 |   0
 JOAO        | JÕAO        |     4 |   0
 JOAO        | JOÁO        |     4 |   0
 JOAO        | JOÂO        |    13 |   0
 JOAO        | JOAÕ        |     5 |   0
 JOAOZINHO   | JOÃOZINHO   |     4 | 100
...
 JOSE        | JOSÉ        | 19652 | 100
 JOSE        | JOSE        |   278 |   1
 JOSE        | JÓSE        |     1 |   0
 JOSE        | JÓSÉ        |     2 |   0
 JOSE        | JOSÈ        |     2 |   0
...
```
foram filtrados com `p>3`. Se filtrados com `p<3` temos
 
```
 firstname | bestname  | freq  
-----------+-----------+------
 ANTONIO   | ANTÕNIO   | 22
 ...
 JOAO      | JOÂO      | 13
 JOAO      | JOAÕ      | 5
 JOAO      | JÕAO      | 4
 JOAO      | JOÁO      | 4
```
SQL abaixo

```sql

-- new
WITH tfreq AS (
   SELECT unaccent(firstname) as firstname, 
          firstname as bestname, 3 as freq
   FROM temp3b
    UNION ( 
   SELECT initcap(firstname), initcap(( 
            -- captura de variante acentuada por agregação de sub-variantes
            SELECT regexp_replace(lib.mostaccented_agg(x),'\s.+$', '') 
            FROM unnest(t."array_agg") t(x)
          )) as bestname,
          count(*) AS freq
    FROM temp2 t
    WHERE firstname IN (  
        -- filtragem (criterios chutados)
        SELECT  firstname as vname
        FROM temp2
        WHERE length(firstname)>2
        GROUP BY 1
        HAVING count(*)>2
    )
    GROUP BY 1, 2
 )) SELECT firstname, bestname, sum(freq) as freq 
    FROM tfreq
    GROUP BY 1,2
    ORDER BY 1,2
;

 

-- DROP MATERIALIZED VIEW temp2_firstname;
CREATE MATERIALIZED VIEW temp2_firstname AS
WITH tfreq AS (
   SELECT firstname, ( 
            -- captura de variante acentuada por agregação de sub-variantes
            SELECT regexp_replace(lib.mostaccented_agg(x),'\s.+$', '') 
            FROM unnest(t."array_agg") t(x)
          ) as bestname,
          count(*) AS freq
    FROM temp2 t
    WHERE firstname IN (  
        -- filtragem (criterios chutados)
        SELECT  firstname as vname
        FROM temp2
        WHERE length(firstname)>2
        GROUP BY 1
        HAVING count(*)>2
    )
    GROUP BY 1, 2
    ORDER BY 1
 )
 SELECT lib.similarwords_to_regex_agg(bestname) -- cria regex
 FROM ( -- VIEW para relatorios de análise dos chutes
     SELECT tfreq.firstname, tfreq.bestname, tfreq.freq,
           round(100*freq/maxfreq) as p
     FROM tfreq INNER JOIN (
        SELECT firstname, max(freq) as maxfreq 
        FROM tfreq GROUP BY 1
     ) tmax ON tfreq.firstname=tmax.firstname
     ORDER BY 1, 4 DESC, 2
 ) t
 WHERE p>3 -- (criterio chutado)
 GROUP BY firstname
;


-----

select * from temp2_firstname where freq>=5;

UPDATE temp2 SET firstname = regexp_replace(name2,'\s.+$', '');

select firstname, (
  select regexp_replace(lib.mostaccented_agg(x),'\s.+$', '') 
  from unnest("array_agg") t(x)
) as nac 
from temp2 order by id;


## Env. prepare
For Localhost... PostgreSQL Setup Wizard: choose env. at [enterprisedb.com/downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads#linux) and get adequate  `file.run`, 

```
sudo chmod +x ./postgresql-9.6.2-3-linux-x64.run
sudo ./postgresql-9.6.2-3-linux-x64.run
```
After all, it [is ugly for a plug-and-play solution](http://stackoverflow.com/q/43055316/287948), but, `sudo su - postgres` and `alter user postgres password 'postgres'`

OR terminal ... For 9.5 is direct, for last (9.6.x) see https://www.postgresql.org/download/linux/ubuntu/ with Xenial option.
 
```
sudo apt-get update
sudo apt install postgresql postgresql-contrib postgis
```

see also [digitalocean.com/install-and-use-postgresql-on-ubuntu-16](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04).
... `PGPASSWORD=postgres psql -h localhost -U postgres pubperson`


## Step-1


```sql

/**
 * Library of selected functions for use in the pubperson schema.
 * Builds the "SQL framework" of the PublicPerson project.
 * @version 1.0.0-alpha04
 * @see https://github.com/datasets-br/public-person
 */

CREATE EXTENSION IF NOT EXISTS PLpythonU; -- on error use 
  -- sudo apt install postgresql-contrib postgresql-plpython
  -- sudo service postgresql restart

CREATE EXTENSION IF NOT EXISTS fuzzystrmatch;

CREATE EXTENSION IF NOT EXISTS unaccent;

-- -- -- --
CREATE schema IF NOT EXISTS lib;

/**
 * Get all CSV file.
 * @return table of text-array.
 */
CREATE OR REPLACE FUNCTION lib.get_csvfile(
  file text,                 -- the complete path with file name (eg. '/tmp/my.csv')
  delim_char char(1) = ',',  -- filed separator
  quote_char char(1) = '"'   -- quotation
) RETURNS setof text[]  AS $f$
  import csv
  return csv.reader(
     open(file, 'rb'),
     quotechar=quote_char,
     delimiter=delim_char,
     skipinitialspace=True,
     escapechar='\\'
  )
$f$ immutable language PLpythonU;
-- for lib.get_csvline() see http://stackoverflow.com/a/42929480/287948

/**
 * Check CPF (last two digits of check).
 * @return string NULL or CPF.
 */
CREATE OR REPLACE FUNCTION lib.cpf_whengood(
  cpf text -- a 11-digits only string
) RETURNS text AS $f$
    if (not cpf) or (len(cpf) < 11):
        return None
    inteiros = map(int, cpf)
    novo = inteiros[:9]
    while len(novo) < 11:
        r = sum([(len(novo)+1-i)*v for i,v in enumerate(novo)]) % 11
        if r > 1:
            f = 11 - r
        else:
            f = 0
        novo.append(f)
    if novo == inteiros:
        return cpf
    return None
$f$ immutable language PLpythonU;

/**
 * List a filesystem's folder content.
 * @return table of file names.
 */
CREATE OR REPLACE FUNCTION lib.csv_scan_sources(
   filepath text  -- something as '/tmp/test/*.txt'
) RETURNS setof text  AS $f$
  import glob
  return sorted(glob.glob(filepath))
$f$ immutable language PLpythonU;

/**
 * Updates serial ID of a table.
 * @return table of file names.
 */
CREATE OR REPLACE FUNCTION lib.set_serial_tomax(
  tname text,   -- table name
  id_name text  -- field name of ID
) RETURNS void AS $f$
BEGIN
      EXECUTE format(
        'SELECT setval(pg_get_serial_sequence(%L, %L), coalesce(max(%s),0) + 1, false) FROM %s;',
        tname, id_name, id_name, tname
      );
END
$f$ language PLpgSQL;

/**
 * Reduce an array to the selected indexes.
 * @return array.
 */
CREATE OR REPLACE FUNCTION lib.array_select_idx(
   anyarray,     -- input array
   idxs int[]  -- the indexes to be selected
) RETURNS anyarray  AS $f$
   SELECT array_agg(x)
   FROM (
     SELECT $1[x] AS x FROM unnest($2) t(x)
   ) t2;
$f$ immutable language SQL;


/**
 * Produces a base58-checksum.
 * @return base58 string.
 * @comment for hashes use lib.hexa2base58( digest('HELLO!','sha1') )
 * @comment for base64 use encode( digest('HELLO!','sha1'), 'base64' )
 BUG: not working for hexa, not reducing.
 */
CREATE OR REPLACE FUNCTION lib.hexa2base58(
   unencoded_hexa_string text  -- something as SHA1 hexa digest
) RETURNS text  AS $f$
  import base58  # pip install base58
  return base58.b58encode(unencoded_hexa_string)
$f$ immutable language PLpythonU;


--- ---- -----

/**
 * Extracts Brazilian's birth day from a "old standard" string.
 * @return integer array of day-month-year.
 */
CREATE OR REPLACE FUNCTION lib.parse_birth_br(
  text   -- input string
) RETURNS int[] AS $f$
	SELECT CASE WHEN dia>0 AND dia<31 AND mes>0 AND mes<13 AND ano < EXTRACT(YEAR FROM now()) THEN array[dia,mes,ano] ELSE array[]::int[] END as d
	FROM (
	  SELECT
	    d[1]::int as dia,
	    COALESCE(  d[2],  ('{"JAN":1,"FEV":2,"MAR":3,"ABR":4,"MAI":5,"JUN":6,"JUL":7,"AGO":8,"SET":9,"OUT":10,"NOV":11,"DEZ":12}'::JSON)->>upper(substr(d[3],1,3))  )::int as mes,
	    COALESCE(  d[4]::int, 1900+d[5]::int ) as ano
	  FROM regexp_matches($1,'^\s*(\d\d)[\-/]?(?:(\d\d)|([A-Za-z]+))[\-/]?(?:(\d\d\d\d)|(\d\d))\s*$') t(d)
	) t2
	;
$f$ immutable language SQL;

/**
 * Extracts Brazilian's birth day from a "old standard" string.
 * Uses lib.parse_birth_br().
 * @return date internal format.
 */
CREATE OR REPLACE FUNCTION lib.parse_birth_br2iso(text) RETURNS date AS $f$
DECLARE
  aux text;
BEGIN
	SELECT CASE WHEN
		array_length(d,1) IS NULL THEN NULL::text
		ELSE format('%s-%s-%s',d[3],d[2],d[1])
	       END INTO aux
	FROM lib.parse_birth_br($1) t(d);
	RETURN aux::date;
	EXCEPTION WHEN others THEN   -- avoids out of range as 1963-2-29
		RETURN NULL::date;
END;
$f$ immutable language PLpgSQL;

/**
 * Reduce to distincts and sort an array.
 */
CREATE OR REPLACE FUNCTION lib.array_distinct(
      anyarray,             -- input array
      boolean DEFAULT false -- flag to ignore nulls
) RETURNS anyarray AS $f$
      SELECT array_agg(DISTINCT x ORDER BY x)  -- sorts also with no orderBy
      FROM unnest($1) t(x)
      WHERE CASE WHEN $2 THEN x IS NOT NULL ELSE true END;
$f$ LANGUAGE SQL IMMUTABLE;

------

CREATE or replace function lib.jsonb_array2ints(jsonb)
    returns int[]
    language sql
as $f$
	SELECT array_agg(x::int)
	FROM jsonb_array_elements_text($1) t(x)
$f$;

CREATE or replace function lib.jsonb_array2texts(jsonb)
    returns text[]
    language sql
as $f$
	SELECT array_agg(x::text)
	FROM jsonb_array_elements_text($1) t(x)
$f$;

-- Algoritmo para a escolha do nome canônico =

/**
 * Get accented words from two mixed word names.
 * USO select lib.mostaccented(lib.mostaccented('MÃE PAI Ho','MAE PAI HÓ'),'MÃE PÁI HO');
 * pode ser função agregativa! lib.mostaccented_agg(name) as mostacc_name
 */
CREATE OR REPLACE FUNCTION lib.mostaccented(
      text,  -- input name version 1
      text   -- input name version 2
) RETURNS text AS $f$
  SELECT  CASE WHEN $1='' THEN $2 WHEN $2='' THEN $1 ELSE (
    SELECT array_to_string(array_agg(
      CASE
      WHEN unaccent(p1)=p1 THEN p2
      WHEN length(regexp_replace(p1,'[a-zA-Z0-9]','','g'))<length(regexp_replace(p2,'[a-zA-Z0-9]','','g')) THEN p2
      ELSE p1
      END
    ),' ', '')
    FROM unnest(regexp_split_to_array($1, E'\\s+')) WITH ORDINALITY a(p1,n1) INNER JOIN
         unnest(regexp_split_to_array($2, E'\\s+')) WITH ORDINALITY b(p2,n2) ON n1=n2
  ) END;
$f$ LANGUAGE SQL IMMUTABLE;

DROP AGGREGATE lib.mostaccented_agg (text);

CREATE AGGREGATE lib.mostaccented_agg (text) (
    sfunc = lib.mostaccented,
    stype = text,
    initcond = ''
);

CREATE OR REPLACE FUNCTION lib.jsonb_array_mostaccented(JSONb) AS $f$
  SELECT lib.mostaccented_agg(x)
  FROM   jsonb_array_elements_text($1) t(x);
$f$ LANGUAGE SQL IMMUTABLE;


-----

CREATE FUNCTION lib.ptbr_pessoa_nomeproprio(p text) RETURNS text AS $f$
BEGIN
  p := initcap(trim(  regexp_replace($1,'\s+',' ','g')  ));
  p := regexp_replace(p, ' (?:jr\.?|j[uú]nior)$',' Júnior', 'i');
  p := replace(p, ' E ', ' e ');
  RETURN regexp_replace(p, ' (d)([eao]|[ao]s) ', ' d\2 ', 'gi');
  END;
$f$ immutable LANGUAGE PLpgSQL;


----

/**
 * Concatenate strings ignoring NULLs and empties.
 */
CREATE or replace FUNCTION lib.concat_notnull(
  text,   -- first string to concat
  text   -- first string to concat
  --,p_sep text DEFAULT ' ' -- separator
) RETURNS text AS $f$
  SELECT CASE
    WHEN $1 IS NULL OR $1='' THEN $2
    WHEN $2 IS NULL OR $2='' THEN $1
    ELSE $1 || ' ' || $2
  END;
$f$ immutable language SQL;

CREATE AGGREGATE lib.concat_notnull_agg(
  basetype    = text,
  sfunc       = lib.concat_notnull,  -- bug postgresql not accept default sep
  stype       = text,
  initcond    = ''
);


/**
 * Metaphone of each word of the name.
 */
CREATE OR REPLACE FUNCTION lib.metaphone_words(
      text,           -- input name or phrase
      int DEFAULT 6   -- maximum metaphone lenght
) RETURNS text AS $f$
  SELECT  CASE WHEN $1='' OR $1 IS NULL OR $2 IS NULL OR $2<=0 THEN NULL ELSE (
    SELECT
      lib.concat_notnull_agg(CASE
        WHEN x='E' or X='DE' or x='DA' or x='DAS' or x='DO' or x='DOS' THEN ''  --  use array-pos or string-pos
        ELSE metaphone(x,$2)
        END
      )
    FROM unnest(regexp_split_to_array(upper($1), E'\\s+')) t(x)
  ) END;
$f$ LANGUAGE SQL IMMUTABLE;
```

# Step2 - pubperson schema

```sql


/**
 * Produces a base58-checksum.
 * @return base58 string.
 * @comment for hashes use lib.hexa2base58( digest('HELLO!','sha1') )
 * @comment for base64 use encode( digest('HELLO!','sha1'), 'base64' )
 */
CREATE OR REPLACE FUNCTION pubperson.stdhash(
   urn text,          -- something as 'maria.da.silva:1964-02-11:br;sp;campinas'
   cut int DEFAULT 9  -- as CPF
) RETURNS text  AS $f$
  SELECT substr( lib.hexa2base58(digest($1,'sha256')), 1, cut);
$f$ immutable language SQL;


CREATE OR REPLACE FUNCTION pubperson.make_urn(
   name text,
   bdate date
) RETURNS text  AS $f$
  SELECT translate(unaccent(name),' ','.')||':'||bdate::text;
$f$ immutable language SQL;

CREATE OR REPLACE FUNCTION pubperson.stdhash_gambi(
   input_text text,          -- something as 'maria.da.silva:1964-02-11:br;sp;campinas'
   cut int DEFAULT 9  -- as CPF
) RETURNS text  AS $f$
  SELECT substr(
    translate(
    	encode(  digest($1,'sha256'),  'base64'  )
    	,'=+/'
    	,'-._'
    )
    ,1
    ,$2
  );
$f$ immutable language SQL;

--DROP FUNCTION pubperson.stdhash_gambi(text,date);
CREATE OR REPLACE FUNCTION pubperson.stdhash_gambi(
  name text,
  bdate date,
  cut int DEFAULT 9  -- as CPF
) RETURNS text  AS $f$
  select pubperson.stdhash_gambi(pubperson.make_urn($1,$2),$3)
$f$ immutable language SQL;
-- select cod, count(*) as n, array_agg(id) as ids FROM (
--   select pubperson.stdhash_gambi(name, birthdate,8) as cod, id from pubperson.person
-- ) t group by cod having count(*)>1 order by 2 desc;



