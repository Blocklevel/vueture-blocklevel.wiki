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

# Utils #
By default `vueture-blocklevel-sass-utils` is installed by npm. This package contains some useful mixins, functions and extends to speed up styling your project. Be sure to read the [docs](https://github.com/Blocklevel/vueture-blocklevel-sass-utils/blob/master/README.md).