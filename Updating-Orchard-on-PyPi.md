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


## Iterate the version number in setup.py

## Push changes to Github

## Push changes to PyPi

From inside the working Orchard directory:

```
python setup.py sdist upload -r pypi
```

