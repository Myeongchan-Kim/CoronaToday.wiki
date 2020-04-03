
# How to run
## Installation
```shell
$ pip install -e .
```
## Run server for development
```shell
$ export FLASK_APP=flaskr
$ export FLASK_ENV=development
$ flask run
```

# Other executions
## Init database
```shell
$ flask init-db
```

## Test functions
```shell
$ # Should after pip install -e .
$ pip install pytest coverage
$ pytest 
```
