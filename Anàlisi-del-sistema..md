| Taula de continguts     |
| ------------------ |
[2.1 Definició del sistema ](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/An%C3%A0lisi-del-sistema.#definici%C3%B3-del-sistema)
| [2.2 Establiment de requisits](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/An%C3%A0lisi-del-sistema.#establiment-de-requisits)
| [2.3 Definició d’interfícies d’usuari](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/An%C3%A0lisi-del-sistema.#definici%C3%B3-dinterf%C3%ADcies-dusuari)
| [2.4 Especificació del pla de proves](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/An%C3%A0lisi-del-sistema.#especificaci%C3%B3-del-pla-de-proves)

## Definició del sistema 

El sistema es compon de quatre components per a poder funcionar: 
  - Node-red
  - Grafana
  - Sentilo
  - InfluxDB


##  Establiment de requisits  

Aquests requisits ja estan coberts en el punt 1.3 d'estudi de viabilitat d'acord amb el que el client podria requerir.

[Requisits](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Estudi-de-viabilitat#Definici_dels_requisits_del_sistema)


##  Definició d’interfícies d’usuari 

La meva interfície per a l'usuari està elaborada al dashboard de Node-RED, una eina molt útil que em permet donar-li visibilitat de forma gràfica al nucli del meu projecte. També vaig tenir en compte una altra classe d'eines per crear aquesta interfície, com les Qt i altres, però a la fi em vaig decantar per aquesta opció perquè és que millor s'acoblava a les meves necessitats.

<br>

Imatge que mostra la interfície gràfica que ara mateix es troba operativa per al client final:


<img src="https://i.imgur.com/P5qI0yc.png" alt="Paris" align="right"> 


Imatge dels nodes que permeten introduir les dades a la base de dades amb l'interfície gràfica:


[[https://i.imgur.com/CU7cSMU.png|500px]]

* Node "Interfaz cliente":

<p align="center">
<img src="https://i.imgur.com/AeJguD7.png">
</p>

* Funció: Generar un formulari amb diversos camps i poder així donar-li una forma a l'usuari de poder introduir les dades del sensor que vulgui visualitzar a la gràfica corresponent.


* Node "Build query":

<p align="center">
<img src="https://i.imgur.com/xjXZzrD.png">
</p>


* Funció: Construeix la query per rebre les mesures provinents del sensor escollit per l'usuari, utilitzant les dades que ha introduït en l'anterior formulari.

* Imatge on es mostra el contingut de aquest node:

<p align="center">
<img src="https://i.imgur.com/koHfWnX.png">
</p>


Nodes que construeixen la gràfica incrustada de Grafana:

<p align="center">
<img src="https://i.imgur.com/bu1NIaU.png">
</p>

[Pàgina on he trobat aquests nodes](https://flows.nodered.org/flow/8e96b8630c4edc866aa0459354033c9b)

## Especificació del pla de proves 

* Prova 1: Al formulari d'introducció de dades, he fet que no es pugui enviar dades en blanc, per evitar així que l'aplicació no funcioni.

<p align="center">
  <img src="https://i.imgur.com/c1uDCEm.png">
</p>


<p align="center"> El camp sense emplenar es posa de color vermell indicant que es requereix un valor abans de poder enviar aquesta informació al següent node del sistema.</p>




