
### clone the project and build with stack

```bash
$ git clone https://github.com/CNMDR3G/hathverse.git
$ cd hathverse && stack init && stack build
```

### initilize the database and run

```bash
$ initdb --locale en_US.UTF-8 -E UTF8 -D '/usr/local/var/postgres'  # can be other directory
$ createuser -s -e -d hathverse
$ createdb hathverse -U hathverse
$ postgres -D /usr/local/var/postgres &  # or systemd
# you can run sql cmd with:
$ psql hathverse -U hathverse
# in hathverse's directory:
$ stack exec hathverse
```

### (Optional) setup docker image

```bash
# on mac:
$ docker-machine start
# or on linux with systemd:
$ sudo systemctl start docker
# download the docker image (~4G, see details in `Dockfile`):
$ docker pull scturtle/hathverse
# test with cmd:
$ docker run -it --rm scturtle/hathverse /bin/bash
```