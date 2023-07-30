# Mixin

## OverWrite

Don't support At

```python

from Remilia.mixin import Mixin,OverWrite

class Demo:
    def hello(self,x:int):
        print(x)
        
@Mixin(Demo)
class MixinDemo:
    @OverWrite.withValue(method="hello")
    def rehello(self,x:int):
        print(x+1)
    
Demo().hello(1)

>>> 2
```

## Accessor

```python
from Remilia.mixin import Mixin,Accessor

class Demo:
    __x=1
    
try:
    print(Demo().__x)
except Exception as e:
    print(e)
    
@Mixin(Demo)
class MixinDemo:
    @Accessor.withValue(method="__x")
    def x():...
    
print(Demo().__x)

>>> 'Demo' object has no attribute '__x'
>>> 1
```

## Inject

support At.INSERT,At.HEAD

```python
from Remilia.mixin import Mixin,Inject,At

class Demo:
    def hello(self):
        pass
    

    
@Mixin(Demo)
class MixinDemo:
    @Inject.withValue(method="hello",at=At.HEAD)
    def hello():
        print("hello world")
    

Demo().hello()

>>>hello world
```

