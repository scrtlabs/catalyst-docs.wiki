**Issue**: Package enigma-catalyst cannot be found 
 
***Solution***: Make sure you have the most up-to-date version of pip installed, by running: 
```
pip install --upgrade pip
```
On Windows, the recommended command is:
```
python -m pip install --upgrade pip
```

---

**Issue**: Package enigma-catalyst fails to install because of outdated setuptools

***Solution***: Upgrade to the most up-to-date setuptools package by running: 
```
pip install --upgrade pip setuptools
```

---

**Issue**: Missing required packages  

***Solution***: Use `requirements.txt` to install all the required dependencies by running:
```
pip install -r requirements.txt
```
