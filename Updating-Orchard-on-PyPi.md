## Make sure you have a .pypirc configuration file

Your .pypirc file should be located at ```~/.pypirc```

It should looke like this: 

```text
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository=https://pypi.python.org/pypi
username=your_username
password=your_password

[pypitest]
repository=https://testpypi.python.org/pypi
username=your_username
password=your_password
```


## 1. Iterate the version number in setup.py

For example change setup.py from:
```python
setup(
    name='nau-orchard',
    version='0.0.2',
    description='A pipeline management generation tool',
```
To:
```python
setup(
    name='nau-orchard',
    version='0.0.3',
    description='A pipeline management generation tool',
```


## 2. Push changes to Github

We assume users changing Orchard know how to push changes via git.

## 3. Push changes to PyPi

From inside the working Orchard directory:

```bash
$ python setup.py sdist upload -r pypi
```

Orchard will now be updated on PyPi.  You can log in and check at https://pypi.python.org/pypi
