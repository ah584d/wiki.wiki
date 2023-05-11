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