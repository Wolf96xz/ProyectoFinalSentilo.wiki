## Configuració de Grafana 

* Per configurar l'aplicació de Grafana, he accedit utilitzant el meu navegador web i introduint la següent url:

<p align="center">
  <img src="https://i.imgur.com/S88zPs8.png">
</p>

* Un cop dins de Grafana, he configurat una nova font de dades provinent de la base de dades d'InfluxDB que he creat amb anterioritat per emmagatzemar les dades dels sensors. Una configuració que es compon dels següents paràmetres:

<p align="center">
  <img width="550" height="525" src="https://i.imgur.com/3HWpLG0.png">
</p>

* Seguidament, he creat un nou dashboard amb diverses gràfiques per mostrar les dades dels diversos sensors que vaig decidir monitorar com a prova de funcionament. Aquesta és la visió general d'aquestes gràfiques, ara explicaré una mica més a fons la seva configuració, que és molt senzilla.

<p align="center">
  <img width="1000px" height="470px" src="https://i.imgur.com/EUEipYE.png">
</p>

* Per configurar el funcionament de cadascuna d'aquestes gràfiques, he anat modificant diversos paràmetres que varien lleugerament segons el sensor que estigui monitorant.

**1. La query que agafa les dades de la BD:**

<p align="center">
  <img src="https://i.imgur.com/QMLAG07.png">
</p>

**2. Valors de visualització de la gràfica**

<p align="center">
  <img width="902px" height="246px" src="https://i.imgur.com/kHpVBUT.png">
</p>

<p align="center">
  <img width="902px" height="198px" src="https://i.imgur.com/mOSlg7P.png">
</p>

<p align="center">
  <img src="https://i.imgur.com/JBT8GEC.png">
</p>









