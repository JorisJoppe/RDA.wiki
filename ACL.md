## ACL ANALYSES

<img src="https://pbs.twimg.com/profile_images/378800000623610259/6b25d02a52f9e944bfd17981071ab758.png"
 alt="rda logo" title="logo" align="right" style="width: 40px;/>
In de ACL directory van dit project worden batch bestanden opgeslagen die door ACL gebruikt worden om data te importeren en  analyses uit te voeren. 

### Doelstelling

Analyse scripts helpen ACL gebruikers eenvoudig auditfile gebaseerde analyses uit te voeren. Per analyse is een wiki-pagina beschikbaar waarin een functionele beschrijving van de analyse is opgenomen (ook gelden voor andere oplossingen dan ACL).

De batchbestanden waarin de scripts voor ACL zijn beschreven kunnen, door de gebruiker in de werkdirectory geplaatst worden en om vervolgens vanuit ACL uit te voeren via:
 
`DO SCRIPT "naam van het batch bestand".bat`

De batchbestanden veronderstellen dat auditfiles zijn geïmporteerd volgens de importroutines die als onderdeel van dit project zijn gedefinieerd. Deze importroutines bepalen:
- tabelnamen
- veldnamen
- velddefinities (type en veldlengte)

### Wat vind je in deze sectie

In de ACL sectie vindt je een beschrijving van:
- de conventies die gebruikt zijn bij het opzetten van de scripts
- de wijze waarop de importscripts zijn opgebouwd

In deze sectie is geen beschrijving van de analyses zelf opgenomen. Deze kun je vinden in de sectie Analyses van deze wiki waar functionele beschrijvingen zijn opgenomen. In deze secties vind je een link naar de code van de betreffende oplossingen.

### Lokaal gebruik van de scripts
 
Het is ook mogelijk om deze volledige repository (als onderdeel van het totale RDA project) te clonen naar een lokale kopie. Je kunt de ACL scripts op twee manieren gebruiken:
- open de scripts in een text-editor en copieer de inhoud naar scripts in ACL. Deze zijn vervolgens als reguliere scripts uit te voeren.
- sla de .bat bestanden op en verwijs vanuit ACL naar deze bestanden met `DO SCRIPT..... script.bat` ACL zal bij uitvoeren van dit commando het script als het ware importeren en uitvoeren. 
De tweede optie heeft het voordeel dat de scripts makkelijker herbruikbaar zijn en ook eenvoudig vervangen kunnen worden door een nieuwe versie. 