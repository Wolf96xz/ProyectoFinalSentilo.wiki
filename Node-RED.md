## Explicació dels nodes que interactuen amb la resta de components del sistema

* Vista general del primer mètode que vaig realitzar per agafar les dades:

<p align="center">
  <img src="https://i.imgur.com/H7bsUef.png">
</p>

* Node "petició sentilo _nombre del sensor_":

<p align="center">
  <img src="https://i.imgur.com/5DElOMx.png">
</p>

**Funció:** Aquest node s'encarrega de construir la query necessària per poder extreure les dades del sensor provinent de la plataforma Sentilo. Emprant la comanda CURL -X GET i usant els següents paràmetres: "Identitiy key", la url i al sensor corresponent.



<p align="center">
  <img width="550px" height="322" src="https://i.imgur.com/QxBgGSL.png">
</p>

**Motiu de la censura:** No puc mostrar la identity key i la resta de credencials perquè són d'origen real i estan protegides per aquesta raó, posaria en compromís la seguretat del seu sistema.

* Node "exec":

<p align="center">
  <img src="https://i.imgur.com/oIjo5yZ.png">
</p>

**Funció:** Aquest node simplement el que fa és executar la comanda de consulta que li és injectada a través del node anterior, per així poder recollir l'array general que conté tots els valors del sensor en qüestió. 

**Output:**
<p align="center">
  <img src="https://i.imgur.com/BTEg3Lv.png">
</p>

* Node "JSON": 

<p align="center">
  <img src="https://i.imgur.com/3tvz2Wy.png">
</p>

**Funció:** Node que transforma la matriu que es mostra a la imatge anterior en un JSON (JavaScript Object Notation) per poder tractar aquestes dades de millor manera, ja que el node anterior només retornava l'array en forma de string, el que feia impossible obtenir les dades correctament.

**Output**: 


<p align="center">
  <img src="https://i.imgur.com/upBYyCg.png">
</p>


* Node "Seleccio dintre l'array":

<p align="center">
  <img src="https://i.imgur.com/7mgpfvn.png">
</p>


**Funció:** Node que el que fa és obtenir la matriu denominada "Observations" que porta amb si el JSON que hem construït en el punt anterior, el qual conté els valors del sensor en qüestió amb el seu "timestamp" i el seu valor numèric. Cosa que em permet fer un pas més per poder introduir aquests valors en una BD que explicaré més endavant.

**Output:**
<p align="center">
<img src="https://i.imgur.com/cAnzP4T.png">
</p>
<p align="center">
<img src="https://i.imgur.com/yEZfCir.png">
</p>


* Node "Introducció dades InfluxDB":

<p align="center">
  <img src="https://i.imgur.com/tYZtGn9.png">
</p>

**Funció:** Aquest node recorre un a un els valors de l'array "observations" i insereix el seu contingut en format json per poder així tractar-los de forma individual com correspon. Vaig haver de realitzar aquesta funció perquè m'era impossible tractar amb aquests objectes de qualsevol altra forma per poder inserir-los en la BD corresponent. En els nodes següents s'explica com es van desgranant aquestes dades.

**Output i contingut del node:**

<p align="center">
<img width="500px" height="175px" src="https://i.imgur.com/UM9AFBv.png">
</p>

<p align="center">
<img src="https://i.imgur.com/EKw7R9B.png">
</p>

* Node "Sustraccio de dades":

<p align="center">
  <img src="https://i.imgur.com/qnjYEjQ.png">
</p>

**Funció:** Aquest node recorre l'array que retorna el node anterior per així poder tornar-los un a un, amb els seus valors corresponents i facilitar la seva introducció en la BD, evitant errors de format i longitud. A la imatge corresponent explicaré amb més detall, zones del codi que puguin ser interessants i clau per al processament d'aquestes dades.

**Output i contingut del node:**

<p align="center">
<img width="500px" height="175px"  src="https://i.imgur.com/CWdANw8.png">
</p>


<p align="center">
<img src="https://i.imgur.com/u09yhtN.png">
</p>




* Node "Formatting":

<p align="center">
  <img src="https://i.imgur.com/sJrGS3K.png">
</p>


**Funció:** Aquest node simplement el que fa és tornar a convertir en un senzill json aquests valors individuals que he obtingut gràcies al node anterior, per a així assegurar-me que els valors s'emmagatzemen a la base de dades correctament, en les seves columnes corresponents. Asseguraria que sense aquest node l'aplicació funcionària exactament igual, però he preferit no eliminar per a major pulcritud.

**Output i contingut del node:**


<p align="center">
<img src="https://i.imgur.com/tgs7L11.png">
</p>

<p align="center">
<img src="https://i.imgur.com/AVl9xAD.png">
</p>


* Node InfluxDB:


<p align="center">
  <img src="https://i.imgur.com/wXg8SlV.png">
</p>

**Funció:** Aquest node de què s'encarrega és d'introduir en una taula d'una base de dades InfluxDB tots aquests valors que retorna el node anterior. En aquest cas he creat quatre nodes d'aquest tipus per a cada un dels sensors amb els quals he decidit treballar per comprovar el funcionament d'aquesta aplicació. En l'apartat que realitzaré sobre InfluxDB donaré més detalls sobre aquest emmagatzematge de dades.

**Contingut del node**:

<p align="center">
  <img src="https://i.imgur.com/3Dv153h.png">
</p>

## Conclusió

Amb aquests nodes he aconseguit emmagatzemar els valors dels sensors de la plataforma Sentilo correctament en les bases de dades corresponents i visualitzar-les amb Grafana. En el futur, tot aquest sistema es podria optimitzar i alleugerir per a una major funcionalitat, tenint en compte l'allotjament d'aquest servei a una unitat en el núvol i altres millores que aniré implementant amb el pas el temps.




















