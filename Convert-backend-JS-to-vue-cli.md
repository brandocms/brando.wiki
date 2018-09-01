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
````

In `assets/backend/src/main.js`:

`import '@/styles/app.scss'`

In `assets/backend/src/styles/app.scss`:

```scss

$fa-font-path: "../../public/fonts";
@import "~villain-editor/dist/villain-editor.css"; # change

```

