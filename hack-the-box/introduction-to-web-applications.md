# INTRODUCTION TO WEB APPLICATIONS

Aquest mòdul explica com estan fetes les pàgines web per dins i quins problemes de seguretat solen tenir. Les preguntes són curtes i serveixen per comprovar que s'ha entès cada idea. A sota es comenta cada captura.

## Com es construeix una pàgina

Les primeres preguntes són sobre les peces bàsiques d'una web: l'etiqueta per posar una imatge i la manera d'alinear el text a l'esquerra. Són conceptes de com es munta visualment una pàgina.

![Pregunta sobre posar una imatge](../.gitbook/assets/wa-01-img.png)

![Pregunta sobre alinear el text](../.gitbook/assets/wa-02-css.png)

## Contrasenyes a la vista

Demanen mirar el formulari d'accés d'una pàgina. Dins del codi hi havia una contrasenya amagada però visible per a qui el mira. Lliçó clara: el que es posa al codi d'una web el pot veure qualsevol.

![Contrasenya trobada al formulari](../.gitbook/assets/wa-03-passwords.png)

## Text que s'escapa

Aquí es prova què passa si en un camp d'una web, en lloc d'un nom, s'hi escriu un tros de codi. La pàgina l'interpreta i mostra un enllaç. És la base d'un problema típic: si una web es refia del que escriu l'usuari sense comprovar-ho, es pot colar contingut que no tocava.

![Codi escrit en un camp de text](../.gitbook/assets/wa-04-htmlinj.png)

## Preguntes de repàs

Una tanda de preguntes curtes sobre com funcionen les webs per dins: amb quin sistema s'associa un paquet de programes concret, què vol dir un codi de resposta del servidor, i quin tipus de base de dades és una de coneguda.

![Pregunta del sistema](../.gitbook/assets/wa-05-wamp.png)

![Pregunta del codi de resposta](../.gitbook/assets/wa-06-201.png)

![Pregunta de la base de dades](../.gitbook/assets/wa-07-firebase.png)

## Demanar dades canviant l'adreça

Es veu que canviant un número a l'adreça de la pàgina es poden demanar dades d'un altre usuari. Lliçó: si una web no comprova qui demana què, es poden veure dades d'altres persones només canviant l'enllaç.

![Demanant dades amb l'adreça](../.gitbook/assets/wa-08-api.png)

## Classificar un problema conegut

Última pregunta: a quin tipus de problema pertany una vulnerabilitat coneguda concreta. Serveix per posar nom a les diferents famílies de problemes de seguretat.

![Pregunta de classificació](../.gitbook/assets/wa-09-cve.png)

## Mòdul completat

Pantalla final que confirma que el mòdul està acabat.

![Mòdul completat](../.gitbook/assets/wa-10-completat.png)

## Conclusió

**El que pot sortir malament:** deixar contrasenyes o dades dins del codi de la web, refiar-se del que escriu l'usuari sense comprovar-ho, i no comprovar qui demana cada dada (es poden veure dades d'altres canviant l'enllaç).

**Com es protegeix:** no posar mai res sensible al codi de la pàgina, comprovar i netejar sempre el que escriu l'usuari, i verificar que cada persona només pot veure les seves dades.
