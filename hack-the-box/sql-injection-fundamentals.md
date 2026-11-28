# SQL INJECTION FUNDAMENTALS

**Tipus:** Fundamental

Aquest mòdul explica com funcionen les bases de dades (MySQL) i com una web mal feta deixa que un atacant "coli" les seves pròpies ordres a la base de dades: la **injecció SQL**. A sota es comenta cada captura.

## Primers passos amb MySQL

Les primeres seccions són per aprendre a parlar amb la base de dades i fer consultes.

**Connectar i llistar bases de dades** → la primera que surt és **employees**.

![Primera base de dades](../.gitbook/assets/sql-01-intromysql.png)

**Buscar un dato concret** (el número del departament "Development") → **d005**.

![Número de departament](../.gitbook/assets/sql-02-statements.png)

**Una consulta amb condicions** (cognom de l'empleat que compleix dues condicions) → **Mitchem**.

![Cognom de l'empleat](../.gitbook/assets/sql-03-queryresults.png)

**Comptar registres amb operadors** (condicions combinades amb AND/OR/NOT) → **654**.

![Nombre de registres](../.gitbook/assets/sql-04-operators.png)

## Trencar la lògica de la consulta

Aquí comença l'atac de veritat. A la pantalla de login es "trenca" la consulta perquè doni per bo un usuari sense saber la contrasenya. Entrant com l'usuari `tom` surt un flag.

![Login saltat amb el flag](../.gitbook/assets/sql-05-subverting.png)

## Fer servir comentaris

Amb comentaris SQL es pot tallar la part de la consulta que molesta i entrar com qualsevol usuari. Entrant com l'usuari amb id 5 s'obté un altre flag.

![Flag amb comentaris](../.gitbook/assets/sql-06-comments.png)

## UNION: ajuntar resultats

La clàusula UNION permet ajuntar els resultats de dues consultes. Comptant els registres de dues taules unides surt **663**.

![Registres amb UNION](../.gitbook/assets/sql-07-unionclause.png)

## Injecció amb UNION

Aprofitant UNION dins d'una web vulnerable es poden treure dades que no toquen. Per exemple, preguntar amb quin usuari està connectada la base de dades → **root@localhost**.

![Usuari de la base de dades](../.gitbook/assets/sql-08-unioninjection.png)

## Treure dades de la base (enumeració)

Un cop dins, es poden anar llistant bases de dades, taules i columnes fins a arribar a dades sensibles, com el **hash de contrasenya** d'un usuari.

![Hash d'un usuari](../.gitbook/assets/sql-09-dbenum.png)

## Llegir fitxers del servidor

La injecció no només serveix per a dades de la base: amb prou permisos es poden **llegir fitxers** del servidor. Llegint el codi d'una pàgina s'obté la contrasenya de la base de dades.

![Contrasenya llegida d'un fitxer](../.gitbook/assets/sql-10-readingfiles.png)

## Escriure fitxers al servidor

I encara més: es poden **escriure fitxers**, com una petita pàgina (webshell) que permet executar ordres al servidor. Amb això s'arriba a un flag.

![Flag amb una webshell](../.gitbook/assets/sql-11-writingfiles.png)

## Skills Assessment

Prova final sobre la web de l'empresa fictícia *chattr GmbH*: un test complet d'injecció SQL en caixa negra.

**Hash de contrasenya de l'usuari 'admin'** (un hash Argon2).

![Hash de l'admin](../.gitbook/assets/sql-sa1.png)

**Ruta arrel de l'aplicació web** → `/var/www/chattr-prod`.

![Ruta de l'aplicació](../.gitbook/assets/sql-sa2.png)

**Execució remota de codi** i lectura del fitxer del flag final.

![Flag final](../.gitbook/assets/sql-sa3.png)

## Conclusió

**El que pot sortir malament:** si una web construeix les consultes a la base de dades enganxant directament el que escriu l'usuari, aquest pot colar les seves pròpies ordres i saltar-se logins, llegir dades d'altres, i fins i tot llegir o escriure fitxers del servidor i executar ordres.

**Com es protegeix:** no enganxar mai l'entrada de l'usuari dins d'una consulta; fer servir consultes preparades (*prepared statements*), comprovar i netejar el que entra, donar a la base de dades només els permisos justos, i no deixar missatges d'error que donin pistes.
