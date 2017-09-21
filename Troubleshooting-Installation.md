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
**Issue**: Package enigma-catalyst cannot still be found, even after upgrading pip (see above), with an error similar to:
```
Downloading/unpacking enigma-catalyst
Could not find a version that satisfies the requirement enigma-catalyst (from versions: 0.1.dev9, 0.2.dev2, 0.1.dev4, 0.1.dev5, 0.1.dev3, 0.2.dev1, 0.1.dev8, 0.1.dev6)
Cleaning up...
No distributions matching the version for enigma-catalyst
```

***Solution***: In some systems (this error has been reported in Ubuntu), pip is configured to only find stable versions by default. Since Catalyst is in alpha version, pip cannot find a matching version that satisfies the installation requirements. The solution is to include the `--pre` flag to include pre-release and development versions:
```
pip install --pre enigma-catalyst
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
---

**Issue**: Installation fails with error: `fatal error: Python.h: No such file or directory`

***Solution***: Some systems (this issue has been reported in Ubuntu) require `python-dev` for the proper build and installation of package dependencies. The solution is to install the python-dev, which is independent of the virtual environment. In Ubunutu, you would need to run:
```
sudo apt-get install python-dev
```