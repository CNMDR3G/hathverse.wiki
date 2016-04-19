## Clone the project and build with stack

```bash
$ git clone https://github.com/CNMDR3G/hathverse.git
$ cd hathverse && stack init && stack build
```

## Initilize the database and run

```bash
$ initdb --locale en_US.UTF-8 -E UTF8 -D '/usr/local/var/postgres'  # can be other directory
$ createuser -s -e -d hathverse
$ createdb hathverse -U hathverse
$ postgres -D /usr/local/var/postgres &  # or systemd
# add some data:
# (probably this should be done after hathverse has been started
# otherwise you'll find some error messages about missing table.)
$ cat init.sql | psql hathverse -U hathverse
# in hathverse's directory:
$ stack exec hathverse
```

## Setup docker image

```bash
# on mac:
$ docker-machine start
# or on linux with systemd:
$ sudo systemctl start docker
# build the docker image (need to download ~300MB and take a while):
$ docker build -t scturtle/hathverse:alpine .
# test with cmd:
$ docker run -it --rm scturtle/hathverse:alpine
```