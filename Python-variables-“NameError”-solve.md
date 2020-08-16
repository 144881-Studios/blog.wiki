# 1.
```python
def j() :
 c = 1
print(c)
```
```
Traceback (most recent call last) :
    File 'main.py' , line 3, in <module>
        print(c)
              ^
    NameError: Name 'c' is not defined
```
Correct code:
```python
def j() :
 global c
 c = 1
print(c)
```
# 2.
```python
import sys
stdout.write("Hello world")
```
```
Traceback (most recent call last) :
    File 'main.py' , line 2, in <module>
        stdout.write("Hello world")
        ^
    NameError: Name 'stdout' is not defined
```
Correct code 1:
```python
import sys
sys.stdout.write("Hello world")
```
Correct code 2:
```python
from sys import *
stdout.write("Hello world")
```
Correct code 3:
```python
from sys import stdout
stdout.write("Hello world")
```
# 3.
```python
import os
```
```
Traceback (most recent call last):
    File 'main.py' , line 1, in <module>
        import os
OSError: errno 12
```
Check your device is an iOS device.