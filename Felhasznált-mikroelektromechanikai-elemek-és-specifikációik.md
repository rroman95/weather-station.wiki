# Felhasznált mikroelektromechanikai elemek és specifikációik:  
  
__BME280__  
A BME280 a BOSCH által gyártott elterjedt, költséghatékony,  és relatíve pontos kombinált szenzor, mely képes a hőmérséklet, a nyomás és a páratartalom érzékelésére.  
Forrás: https://datasheet4u.com/datasheet-parts/BME280-datasheet.php?id=1096951  
![](https://github.com/rroman95/weather-station/blob/master/senzor%20spec.png)  
![](https://github.com/rroman95/weather-station/blob/master/BME280.png) 

__DS18B20__  
A DS18B20 a Dallas Semiconductor által gyártott digitális hőszenzor. Az ún. „Egy-Vezeték” protokollt használja az adatok továbbítására. Használható még ún „parazita” módban. Normál esetben a szenzornak három vezetékre van szüksége: Vcc, föld és az adatvezeték. Parazita módban  csak a föld és az adatvezetékek szükségesek, áramot pedig az adatkábelen keresztül kap.  
Specifikációk:  
Mérési tartomány: -55°C to 125°C range  
Működési feszültség:  3.0V – 5.0V  
Mintavételezés: 750ms  
Forrás:https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf  
Tűrési határ:
![](https://github.com/rroman95/weather-station/blob/master/DS18B20_errorcurve.png)

