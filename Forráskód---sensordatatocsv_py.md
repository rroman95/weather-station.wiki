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

Föciklus kezdete
 ```python
 while (now < endtime):  ```
