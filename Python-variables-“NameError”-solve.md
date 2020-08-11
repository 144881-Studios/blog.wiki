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