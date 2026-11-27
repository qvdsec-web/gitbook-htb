# Getting Started

En aquest mòdul es fa un recorregut sencer: mirar quins serveis té una màquina, buscar informació, trobar per on entrar i arribar fins al control total. Tot sobre màquines de pràctiques, amb permís. A sota es comenta cada captura.

## Preparar-se i connectar

Primer es prepara la màquina de treball i es connecta a la xarxa de pràctiques. A la captura es veu aquesta màquina ja llesta.

![Màquina preparada](../.gitbook/assets/gs-01-connect.png)

En connectar-se a un servei, aquest respon amb una línia que diu quin programa és i quina versió té. Aquesta pista és el punt de partida.

![Resposta del servei](../.gitbook/assets/gs-02-banner.png)

## Mirar què té obert la màquina

El primer pas sempre és mirar quines "portes" té obertes la màquina i quins programes hi ha darrere. A la captura es veu la llista: correu de fitxers, accés remot, pàgina web, carpetes compartides i un parell de serveis més.

![Llista de serveis oberts](../.gitbook/assets/gs-03-nmap.png)

**Preguntes sobre aquesta llista:**

Quina versió hi ha en una de les portes → **Apache Tomcat**.

![Pregunta sobre el port 8080](../.gitbook/assets/gs-04-q8080.png)

En quina porta poc habitual hi ha un servei concret → la **2323** (normalment aniria a un altre lloc; moure'l no amaga res, igualment es veu).

![Pregunta sobre el telnet](../.gitbook/assets/gs-05-qtelnet.png)

## Carpetes compartides

Es miren les carpetes compartides de la màquina, s'entra a la que està oberta i es llegeix un fitxer que hi havia a dins. La idea: una carpeta compartida mal protegida deixa veure fitxers que no hauria.

![Entrant a la carpeta compartida](../.gitbook/assets/gs-06-smbclient.png)

![Llegint el fitxer de dins](../.gitbook/assets/gs-07-smbflag.png)

![Pregunta de les carpetes](../.gitbook/assets/gs-08-qsmb.png)

## Mirar bé la pàgina web

A les pàgines web sovint hi ha racons amagats. Mirant un fitxer especial que indica què no s'ha d'ensenyar, apareix una pàgina d'administració "secreta". I mirant el codi de la pàgina es troba un comentari oblidat amb una contrasenya de prova. Lliçó: no s'han de deixar contrasenyes ni pàgines amagades a la vista.

![Pistes amagades a la web](../.gitbook/assets/gs-09-robots.png)

![Entrant a la pàgina d'administració](../.gitbook/assets/gs-10-adminflag.png)

![Pregunta de la web](../.gitbook/assets/gs-11-qwebenum.png)

## Buscar problemes coneguts

Quan se sap quin programa i versió té una web, es pot mirar si ja té errors coneguts. Aquí la web porta un **WordPress** amb un complement i una versió antics. A les captures es veu la web, la comprovació de la versió i la llista de problemes ja coneguts per a aquesta versió. Lliçó: tenir programes vells és una de les entrades més fàcils.

![La web de WordPress](../.gitbook/assets/gs-12-wordpress.png)

![Comprovant la versió](../.gitbook/assets/gs-13-devtools.png)

![Llista de problemes coneguts](../.gitbook/assets/gs-14-searchsploit.png)

![Pregunta dels problemes coneguts](../.gitbook/assets/gs-15-qexploit.png)

## Entrar i arribar al control total

Amb un accés d'usuari normal, es mira què té permès fer aquest usuari. Resulta que pot fer una acció que li deixa passar a un altre usuari amb més permisos, i així arribar més amunt. Lliçó: donar més permisos dels necessaris obre la porta a pujar fins al control total.

![Entrant amb l'accés donat](../.gitbook/assets/gs-16-ssh.png)

![Passant a un usuari amb més permisos](../.gitbook/assets/gs-17-sudo.png)

![Pregunta del segon usuari](../.gitbook/assets/gs-18-quser2.png)

![Pregunta del control total](../.gitbook/assets/gs-19-qroot.png)

## Una màquina sencera (Nibbles)

Aquí es repeteix tot el procés en una màquina completa de principi a fi: mirar què té obert, entrar per la web i pujar fins al control total.

![Mirant què té obert](../.gitbook/assets/gs-20-nmap-nibbles.png)

Quina versió té el servidor web → **2.4.18**.

![Pregunta de la versió](../.gitbook/assets/gs-21-qapache.png)

![Pregunta del primer fitxer](../.gitbook/assets/gs-22-quser-nibbles.png)

![Pregunta del fitxer final](../.gitbook/assets/gs-23-qroot-nibbles.png)

## Prova final

Una última màquina on cal fer-ho tot sol, sense ajuda, per demostrar que s'ha entès. En superar-la, el mòdul queda tancat.

![Prova final](../.gitbook/assets/gs-24-knowledge.png)

![Mòdul completat](../.gitbook/assets/gs-25-completat.png)

## Conclusió

**El que pot sortir malament:** tenir massa serveis oberts o programes vells, deixar contrasenyes i pàgines amagades a la vista, carpetes compartides sense protegir i usuaris amb més permisos dels que necessiten.

**Com es protegeix:** tenir obert només l'imprescindible i actualitzat, no deixar dades sensibles a la vista, protegir les carpetes compartides i donar a cada usuari només els permisos justos.
