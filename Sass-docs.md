> Vueture comes with SASS out of the box. If you want to use a different CSS preprocessor, install the desired Webpack loader. 

By default `vueture-blocklevel-sass-utils` is installed by npm. This package contains some useful mixins/variables and extends to speed up styling your project. Be sure to read the [vueture-blocklevel-sass-utils docs](https://github.com/Blocklevel/vueture-blocklevel-sass-utils/blob/master/README.md).

Vueture has a basic setup for your styles, the entrypoint is `src/app/assets/sass/app.scss`.

# Folder structure #
## Config ##
* **variables.scss** - Define all your variables here. Be sure to prepend correctly. (examples: `$colorBlue`, `$fontArial`).
* **mixins.scss** - Import your mixins here.
* **functions.scss** - Import your functions here.

## Base ##
* **main.scss** - Global styles to use across your app. This should mainly contain layout styles.
* **fonts.scss** - Include your fonts here.

## Starting your project ##
To be done.