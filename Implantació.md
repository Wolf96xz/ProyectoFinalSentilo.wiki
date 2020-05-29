| Taula de continguts     |
| ------------------ |
[5.1 Formació ](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Implantaci%C3%B3#formaci%C3%B3)
| [5.2 Implantació del sistema i proves](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Implantaci%C3%B3#implantaci%C3%B3-del-sistema-i-proves)
| [5.3 Nivell de serveis](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Implantaci%C3%B3#nivell-de-serveis)
| [5.4 Aceptació del sistema ](https://github.com/Wolf96xz/ProyectoFinalSentilo/wiki/Implantaci%C3%B3#aceptaci%C3%B3-del-sistema)


## Formació 

* La idea que tinc per formar a un usuari final i així pugui utilitzar el meu projecte és ensenyar-li com funciona sobretot la plataforma Sentilo i Grafana, perquè és el que més tocarà de l'aplicació en si. Node-RED no ho veig primordial perquè és el component més allunyat del que un usuari final podria necessitar, és l'element que posa tot en marxa, l'usuari no té per què estar trastejant en aquesta part de l'aplicació.

* Sobretot m'enfocaria a realitzar la formació en l'àmbit de la interfície gràfica que he dissenyat en el dashboard de node-red, que és on més va interactuar l'usuari amb l'aplicació. Hauria d'ensenyar-li que dades ha d'introduir per poder analitzar aquest sensor en concret, per així evitar possibles errors i complicacions en l'acompliment del programa.

* Una interfície gràfica que es troba explicada amb més detall en l'apartat 2.3 d'aquesta wiki, amb una captura aclaridora del seu funcionament bàsic perquè qualsevol usuari pugui comprendre-la sense problema.

## Implantació del sistema i proves 

* La implantació d'aquest projecte està enfocada a l'àmbit dels ajuntaments, concretament en la necessitat que tenen de poder monitorar els sensors que tenen repartits per tota la seva metròpoli amb gràfics millors que els que disposa el mateix Sentilo.

* Encara que també és cert que aquest sistema es podria adaptar a les necessitats de qualsevol altra empresa privada, sempre que utilitzés Sentilo com la seva plataforma principal de recopilació de dades dels seus sensors.

* Les proves que s'haurien de realitzar per assegurar l'estabilitat d'aquest sistema serien en cada un dels components que el conformen: Node-xarxa, Grafana, InfluxDB i Sentilo. Sobretot els tres primers perquè són els que més manteniment i configuracions requereixen, ja que es dóna per fet que el Sentilo de què es va a recollir les dades ja està prèviament configurat.

##  Nivell de serveis 

##  Aceptació del sistema

* El grau d'acceptació d'aquest sistema pot variar en funció del que el client pugui requerir a l'hora d'implementar-lo. No és el mateix que un ajuntament vulgui monitorar 10 sensors, que una empresa privada necessiti controlar 50 sensors repartits per tota la comunitat autònoma.

* Factors com aquest determinaran si aquest projecte necessita unes millores abans que d'altres, millores relacionades amb un augment de capacitat en la BD o un millor flux de dades de la plataforma Sentilo a través dels nodes de node-xarxa. Tot està determinat pel context en què es vulgui emprar aquesta eina encara en desenvolupament.

