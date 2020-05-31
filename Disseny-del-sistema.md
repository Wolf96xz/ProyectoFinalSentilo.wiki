| Taula de continguts     |
| ------------------ |
[3.1 Arquitectura del sistema ](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Disseny-del-sistema#arquitectura-del-sistema)
[3.2 Revisió de casos d'ús ](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Disseny-del-sistema#revisi%C3%B3-de-casos-d%C3%BAs)
| [3.3 Persistència de dades: XML / Anàlisi i disseny de bases de dades / ORM](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Disseny-del-sistema#persist%C3%A8ncia-de-dades-xml--an%C3%A0lisi-i-disseny-de-bases-de-dades--orm)


## Arquitectura del sistema 

### Definició de nivells d’arquitectura del sistema 

**Definició de la meva arquitectura:** En aquest apartat mostraré les arquitectures dels components per separat i finalment l'arquitectura del meu projecte en si, a través d'un esquema simple.

* Imatge que mostra l'arquitectura de la qual disposa la plataforma Sentilo:

<p align="center">
  <img width="500" height="375" src="https://sentilo.readthedocs.io/en/latest/_images/arch1.jpg">
</p>

* La arquitectura del meu projecte:

<p align="center">
  <img width="575" height="388" src="https://i.imgur.com/luEUW3i.png">
</p>

**Explicació:** Aquest diagrama mostra com funciona el nucli del meu projecte i com es mouen les dades a través de les diferents aplicacions que he utilitzat per al seu desenvolupament, explicades en punts anteriors d'aquesta wiki. Posteriorment, aquest esquema s'aniria millorant a mesura que el projecte vagi evolucionant, no és ni de bon tros una arquitectura definitiva. Però com a base, penso que aquesta bé i em serveix per poder explicar el meu projecte amb més precisió.

## Revisió de casos d’ús

### Elecció de llicències més adequades.

Aquestes són les llicències que tenen les aplicacions o serveis que he emprat per realitzar el meu projecte final:

* **Node-RED:** Apache License.
* **Sentilo:** European Union Public Licence (EUPL), GNU Lesser General Public License version 3 (LGPL3).
* **Grafana:** Apache License.
* **InfluxDB:** MIT License.


## Persistència de dades: XML / Anàlisi i disseny de bases de dades / ORM

* **Tipus de BD utilitzada per aquest projecte:** InfluxDB

* **Raons:** Perquè permet tenir flexibilitat a l'hora d'emmagatzemar dades dels diferents sensors que provenen de la plataforma Sentilo. És una base de dades fàcilment modificable i em permet tenir un accés ràpid a ella per poder ser modificada en qualsevol moment. A més, és una BD que és compatible amb la resta de components, especialment amb Grafana, que és l'eina de visualització que utilitzo en aquest projecte per veure les dades del sensor.

* **Arquitectura de aquest sistema BD:**

<p align="center">
  <img width="500" height="422" src="https://docs.openstack.org/developer/performance-docs/_images/influxdb-relay.png">
</p>

* **Mostra d'una de les taules de la BD que faig servir al meu projecte:**
<p align="center">

  <img src="https://i.imgur.com/ER8HGV2.png">

</p>




