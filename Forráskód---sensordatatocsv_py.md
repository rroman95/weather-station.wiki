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