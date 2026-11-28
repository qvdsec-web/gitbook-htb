# ATTACKING WEB APPLICATIONS WITH FFUF

**Tipus:** Fundamental · **Tier:** 0

Aquest mòdul ensenya a fer *fuzzing* de webs amb l'eina **ffuf**: provar automàticament moltes paraules d'una llista contra una web per descobrir carpetes, pàgines, extensions, subdominis i paràmetres que no estan enllaçats enlloc. A sota es comenta cada captura.

## Buscar carpetes amagades

Es fa una llista de noms i es prova un per un contra la web; els que responen són carpetes que existeixen encara que no estiguin enllaçades. A més de la carpeta que ja es veia, n'apareix una altra: **forum**.

![Carpeta amagada trobada](../.gitbook/assets/ffuf-01-directory.png)

## Buscar pàgines dins d'una carpeta

Repetint la idea dins de la carpeta `/blog` es troben totes les seves pàgines. Una d'elles conté un flag.

![Flag dins de /blog](../.gitbook/assets/ffuf-02-page.png)

## Fuzzing recursiu

El *recursiu* entra automàticament dins de cada carpeta que troba i hi torna a buscar, fins a trobar més fitxers i un altre flag.

![Flag per fuzzing recursiu](../.gitbook/assets/ffuf-03-recursive.png)

## Buscar subdominis

Igual que amb les carpetes, es pot fer una llista de possibles subdominis i provar-los contra un domini. Sobre `inlanefreight.com` apareix un portal de clients: **customer.inlanefreight.com**.

![Subdomini de clients](../.gitbook/assets/ffuf-04-subdomain.png)

## Buscar VHosts

Un pas més fi que els subdominis: provar noms enviant-los a la mateixa IP i mirar quins responen diferent (VHosts). Sobre `academy.htb` surt un altre: **test.academy.htb**.

![VHost trobat](../.gitbook/assets/ffuf-05-filtering.png)

## Buscar paràmetres (GET)

Les webs sovint accepten paràmetres a l'adreça que no estan a la vista. Fent-ne fuzzing es descobreix quin accepta la pàgina: **user**.

![Paràmetre acceptat](../.gitbook/assets/ffuf-06-paramget.png)

## Buscar valors vàlids d'un paràmetre

Un cop se sap el paràmetre, es prova quin **valor** accepta. Amb el valor correcte, enviat per POST amb `curl`, la web torna un flag.

![Flag per valor del paràmetre](../.gitbook/assets/ffuf-07-value.png)

## Skills Assessment

Prova final: una web de la qual només es té la IP. Cal descobrir-ho tot amb fuzzing i acabar traient dades.

**Subdominis de `*.academy.htb`** → *test, archive, faculty*.

![Subdominis trobats](../.gitbook/assets/ffuf-sa1.png)

**Extensions que accepten els dominis** → `.php .php7 .phps`.

![Extensions trobades](../.gitbook/assets/ffuf-sa2.png)

**La pàgina que diu "You don't have access!"** → la seva adreça completa (amb el port com a `PORT`).

![URL de la pàgina](../.gitbook/assets/ffuf-sa3.png)

**Paràmetres que accepta aquesta pàgina** → *user, username*.

![Paràmetres de la pàgina](../.gitbook/assets/ffuf-sa4.png)

**Provant valors dels paràmetres**, un torna el flag final.

![Flag final](../.gitbook/assets/ffuf-sa5.png)

## Conclusió

**El que pot sortir malament:** deixar carpetes, pàgines, subdominis o paràmetres "amagats" però accessibles; si existeixen, el fuzzing els troba encara que no estiguin enllaçats.

**Com es protegeix:** no confiar que una cosa estigui segura només perquè no està enllaçada; treure el que no s'ha de fer servir, controlar qui pot accedir a cada pàgina i paràmetre, i vigilar els intents massius de peticions (que és com es veu un fuzzing).
