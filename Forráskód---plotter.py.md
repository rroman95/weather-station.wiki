/home/pi/weather-station/plotter.py  
A kód a gyüjtött adatok vizualizására szolgál.  
A klasszikus python plottert és a pandas nevezetü könyvtárat használja, mely a plotter animálására szolgál.  
Használt könyvtárak:  
```python
#!/bin/env python3
from itertools import count
import pandas as pd      # a plotter animálása
import matplotlib.pyplot as plt # python standard plotter
from matplotlib.animation import FuncAnimation
import bme280_output
import os.path #útvonalak összevonása
from datetime import date
import datetime
import time #idö adatok lekérdezése
```
Dátum változásakor a kód új fájlból olvassa be az adatokat. Ezt a dátumváltozást  a jelenlegi idö és a végidö összehasonlításával figyeljük.  
```python
now = datetime.datetime.now()
    endtime = now.replace(hour=23, minute=59,second = 0, microsecond= 0)
    filename = str(date.today())
    if (now>endtime):
```
A filename mindig az adott dátumnak felel meg.  