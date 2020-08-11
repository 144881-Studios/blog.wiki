# 1.
```python
def j() :
 c = 1
print(c)
```
```
Traceback (most recent call last) :
    File 'main.py' , in line 3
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
    File 'main.py' , in line 2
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