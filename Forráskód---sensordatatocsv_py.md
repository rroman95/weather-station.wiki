/home/pi/weather-station/sensordatatocsv.py
Használt könyvtárak:
```python
import csv        # Az adatokat csv (comma separated values) fájlokban mentjük
import time       # a sleep() funkció található itt, mellyel a mintavételezés gyakoriságát állítjuk
import os.path    # az os.path.join egy egyszerű módja több változóból álló fájlnevek/utak összefűzéséhéz
import bme280_output
import ds18b20_therm
from datetime import datetime # A dátum és jelenlegi idő eléréséhez szükséges könyvtárak
from datetime import date
import datetime
```

A kód két fő része a két egybeágyazott ciklusból áll, van egy végtelenített while True: ciklusunk  és egy while (now < endtime): ciklusunk.  A 16-35 sorokban inicializáljuk a használt változóinkat. Fontos, hogy éjfél utáni dátumváltáskor az új csv fájlban íráskor ezek a változók kinullázódjanak illetve a szenzoradatokat tároló változókat már a folyamatos frissítés elött itt frissítjük, hogy ne 0 (valótlan) értékröl induljanak.  

Ezen kódrészlet egy új .csv fájlt nyit, a fájlokat az adott dátum szerint nevezzük el, melyeket az (os.path.join(dir,filename+'.csv'), 'w') segítségével mentünk, ahol dir az elérési útvonal, filename az adott nap dátuma.
```python
    with open(os.path.join(dir,filename+'.csv'), 'w') as csv_file:
        csv_writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
        csv_writer.writeheader()
```

Föciklus kezdet  ``` while (now < endtime): ```
  
A gyüjtött információk klasszikus módon való átlagolása. A NumberOfIterations egy ciklusszámláló, ez adja vissza, hogy mennyiszer vettünk adatokat.
```python
 if (ambient_temperature > max_temp):
                max_temp = ambient_temperature
            if (ambient_temperature < min_temp):
                min_temp = ambient_temperature
            
            all_temperature += ambient_temperature
            all_humidity += humidity
            all_bar += Bar
            
            avg_temperature = all_temperature / NumberOfIterations
            avg_humidity = all_humidity / NumberOfIterations
            avg_bar = all_bar / NumberOfIterations
```
A gyüjtött adatokat egy .csv táblázatban mentsük (comma separated values), melynek minden adott oszlopát külön nevezzük el
az adott adat természete szerint. A továbbiakban ez a táblázat fog segíteni a vizualizálásban.
```python
   info = {
                "Time": current_time,
                "Temp": round(ambient_temperature,2),
                "Grnd.Temp": round(ground_temp,2),
                "Humidity": round(humidity,2),
                "Pressure": round(Bar,2),
                "Avg.Temp": round(avg_temperature,2),
                "Avg.Humidity": round(avg_humidity,2),
                "Avg.Pressure": round(avg_bar, 2),
                "Min.Temp": round(min_temp, 2),
                "Max.Temp": round (max_temp, 2)                
            }

            csv_writer.writerow(info)
```

A ```  print(current_time,round(ambient_temperature,2),round(ground_temp,2), round(humidity,2),round (Bar,2)) ``` sor
a debugolás során használatos. Ez nem ment sehova adatot, pusztán kiírja az értékeket, tesztelése használatos.  
  
Magát a mintavételezés gyakoriságát a ```time.sleep(3600)``` parancs végzi. 3600 másodperc az alapbeállítás, azaz egy óra.
