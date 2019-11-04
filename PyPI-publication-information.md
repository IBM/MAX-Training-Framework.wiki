## Prerequisites

```
$ pip install twine
```

## Create distribution package

```
$ python setup.py sdist
```

## Verify the distribution package

```
$ twine check dist/*
```

## Publish to test.pypi.org
```
$ twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```
