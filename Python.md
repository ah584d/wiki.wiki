### Setup

* echo "alias python=/usr/local/bin/python3.7" >> ~/.zshrc 

* delete version : remove relevant folder from "/Library/Frameworks/Python.framework/Versions/"

### General

* print number
```
print('----> DEBUG', f"{os.getenv(FEATURE_FLAG_CONFIG_KEY, '').count(group_id)}")
```
* string interpolation
```
f'{feature_name}_ENABLED'
```