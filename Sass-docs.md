> Vueture comes with SASS out of the box. If you want to use a different CSS preprocessor, install the desired Webpack loader. 

# Folder structure #
Vueture has a basic setup for your styles, the entrypoint is `src/app/assets/sass/app.scss`.

## Config ##
* **variables.scss** - Define all your variables here. Be sure to prepend correctly. (examples: `$colorBlue`, `$fontArial`).
* **mixins.scss** - Include your mixins here.
* **functions.scss** - Include your functions here.

## Base ##
* **layout.scss** - Layout styles to use across your app. Think of wrappers, sidebars, columns etc.
* **typography.scss** - Define all your headings and paragraphs in here. This should cover most of your typography needs.
* **fonts.scss** - Import your fonts here.

## UI ##
**Tip:** Only use these files for base ui styles. Components can have their own custom styles in the component itself.
* **buttons.scss** - Base button styles.
* **formfields.scss** - Base formfield styles.
* **icons.scss** - Base icon styles.

**Example:**
``` scss
// ui/buttons.scss
.button {
  outline: none;
  background: transparent;
  border: none;
}

// And then in my-button-component.scss
.my-button-component {
  width: 200px;
  font-size: 1.2rem;
}
```
``` html
<!-- Set 2 classes on your component -->
<my-button-component class="button my-button-component">Button component!</my-button-component>
```

## Styling pages and components
Vueture uses [vue-loader](http://vue-loader.vuejs.org/en/index.html) to load components. Styling these is a little bit different. This can either be done in 1 file:
``` vue
<style lang="scss">
.my-component {
  width: 200px;
  height: 200px;
}
</style>
<template>
  <div class="my-component">My component!</div>
</template>
<script>
export default {
}
</script>
```

or in seperate files:
``` vue
<style src="./my-component.scss"></style>
<template src="./my-component.html"></template>
<script src="./my-component.js"></script>
```

Since these files are handled by vue-loader and therefore not included in `app.scss` these files don't know about the app's variables and mixins. If you want to use these in your components and pages just import them in your component:

``` scss
// Import variables
@import '../../../assets/sass/variables.scss';

// Import Sass utils from NPM
@import '~vueture-blocklevel-sass-utils';

.my-component {
  background: $colorBlack;

  @include respond-to('x-small') {
    background: none;
  }
}
```

# Utils #
By default `vueture-blocklevel-sass-utils` is installed by npm. This package contains some useful mixins, functions and extends to speed up styling your project. Be sure to read the [docs](https://github.com/Blocklevel/vueture-blocklevel-sass-utils/blob/master/README.md).