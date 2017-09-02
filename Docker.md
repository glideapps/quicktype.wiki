To run tests locally:

```shell
$ # Build a local docker container
$ docker build --cache-from dvdsgl/quicktype -t quicktype .
$ # run commands in the container
$ docker run -t quicktype test/test
$ # run specific fixtures
$ docker run -t quicktype sh -c "FIXTURE=golang,java test/test"
```