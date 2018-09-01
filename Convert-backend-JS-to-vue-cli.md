## Convert backend JS to vue-cli compatible build

```bash
$ mix deps.update brando
$ cd assets/backend
$ rm -rf node_modules
$ rm -rf build
$ rm -rf config
$ rm -rf .babelrc
$ cp ../../../drma/assets/backend/* .
$ mv styles src
$ mv static public



