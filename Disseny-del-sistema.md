| Taula de continguts     |
| ------------------ |
[3.1 Arquitectura del sistema ](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Disseny-del-sistema#arquitectura-del-sistema)
| [3.2 Revisió de casos d’ús](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Disseny-del-sistema#revisi%C3%B3-de-casos-d%C3%BAs)
| [3.3 Persistència de dades: XML / Anàlisi i disseny de bases de dades / ORM](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Disseny-del-sistema#persist%C3%A8ncia-de-dades-xml--an%C3%A0lisi-i-disseny-de-bases-de-dades--orm)


## Arquitectura del sistema 

### Definició de nivells d’arquitectura del sistema 

**Definició de la meva arquitectura:** En aquest apartat mostraré les arquitectures dels components per separat i finalment l'arquitectura del meu projecte en si, a través d'un esquema simple.

* Imatge que mostra l'arquitectura de la qual disposa la plataforma Sentilo:

<p align="center">
  <img width="500" height="375" src="https://sentilo.readthedocs.io/en/latest/_images/arch1.jpg">
</p>

* Arquitectura Influx-DB:

<p align="center">
  <img width="500" height="375" src="https://docs.openstack.org/developer/performance-docs/_images/influxdb-relay.png">
</p>

* La arquitectura del meu projecte:

<p align="center">
  <img width="575" height="388" src="https://i.imgur.com/luEUW3i.png">
</p>

**Explicació:** Aquest diagrama mostra com funciona el nucli del meu projecte i com es mouen les dades a través de les diferents aplicacions que he utilitzat per al seu desenvolupament, explicades en punts anteriors d'aquesta wiki. Posteriorment, aquest esquema s'aniria millorant a mesura que el projecte vagi evolucionant, no és ni de bon tros una arquitectura definitiva. Però com a base, penso que aquesta bé i em serveix per poder explicar el meu projecte amb més precisió.

### Especificació d’estàndards, normes de disseny i construcció 
Preguntar al Binefa si hace falta.

### Identificació de subsistemes 

No considero que el meu projecte posseeixi cap subsistema, o almenys jo no identificar-correctament com per poder documentar-ho en aquesta secció de la documentació. Potser per la meva falta de coneixement o realment el meu projecte no posseeix subsistemes declarats com a tals.

## Revisió de casos d’ús 

### Revisió dels subsistemes segons els casos d’ús

###  Elecció d’alternatives de components i llicències més adequades
 
###  Especificacions de desenvolupament i proves 

###  Requisits d’implantació 

##  Persistència de dades: XML / Anàlisi i disseny de bases de dades / ORM 