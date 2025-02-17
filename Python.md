### Install on mac
* don't install python through brew
* download from here: https://www.python.org/downloads/macos/
* check that pyhton3 and pip3 are installed: 
```
python3 --version
pip3 --version
```
* update pip3 id needeed:
```
pip3 install --upgrade pip
```

### Setup
* echo "alias python=/usr/local/bin/python3.7" >> ~/.zshrc 

* delete version : remove relevant folder from "/Library/Frameworks/Python.framework/Versions/"

### General

* prints
```
print(f"DEBUG -  {os.getenv(key)}")
```
* string interpolation
```
f'{feature_name}_ENABLED'
```
* copy variable value from vs code, in tab debug console
```
import pprint
pprint.pprint(my_variable)
```

* unpack operator
```
* (Single Asterisk):

    Used to unpack iterables (tuples, lists, etc.) into positional arguments.

    Example: sub(*args) unpacks args = (1, 7) into sub(1, 7).

** (Double Asterisk):

    Used to unpack dictionaries into keyword arguments.

    Example: sub(**args2) unpacks args2 = {'a': 1, 'b': 2} into sub(a=1, b=2).
```

* Math
```
2*2*2 = 2**3
```

* I/O
```
x=int(input('Type the number:'))
```