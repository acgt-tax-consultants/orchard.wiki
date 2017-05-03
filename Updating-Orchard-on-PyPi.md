## Make sure you have a .pypirc configuration file

Your .pypirc file should be located at ```~/.pypirc```

It should looke like this: 

```python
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

