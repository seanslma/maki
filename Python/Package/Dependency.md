# Dependency

## Find package dependencies
```sh
pip install pipdeptree
$ pipdeptree
```

## find missing dependencies
```sh
deptry .
```

## find required min python version
```sh
pip install vermin
vermin --no-tips --eval-annotations --backport typing_extensions src/
# Output e.g.: Minimum required versions: 3.10
```
