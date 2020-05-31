## Configuració del node InfluxDB

<p align="center">
  <img src="https://i.imgur.com/wXg8SlV.png">
</p>

* **Explicació de funcionament:** 
Per poder inserir els valors dels sensors de la plataforma Sentilo en una base de dades d'InfluxDB, hem de configurar un node en node-xarxa que s'encarregui de l'emmagatzemament. Sense aquest node, seria impossible poder introduir aquestes dades a la BD corresponent.

* **Captura on es mostra la configuració d'aquest node amb petites indicacions**:



<p align="center">
  <img src="https://i.imgur.com/3Dv153h.png">
</p>

* **Configuració del servidor on està allotjat aquest InfluxDB**:

<p align="center">
  <img src="https://i.imgur.com/aLgQl6N.png">
</p>


## Mostra de les dades al Influx

* **Com accedir a aquesta BD:**
Per poder accedir a la base de dades on estan emmagatzemats aquests valors, s'ha d'obrir un terminal i executar la comanda "influx" per poder accedir al seu panell de control. Un cop allà, vam seleccionar la base de dades desitjada i vam realitzar un select a la mida que desitgem veure. Un procés que es mostra gràficament en la següent imatge.


<p align="center">
  <img src="https://i.imgur.com/xC1d2oW.png">
</p>









