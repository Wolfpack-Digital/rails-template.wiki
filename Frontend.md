When developing frontend in rails applications you have two options: `sprockets` or `webpacker`. Starting from rails 5.1+ we recommend using [webpacker](https://github.com/rails/webpacker).

# Vue
### Setup
```
# Rails 5.1+
rails new myapp --webpack=vue
# OR
bundle exec rails webpacker:install:vue
```

For more information check [this guide](https://github.com/rails/webpacker#vue)

## Code style

1. Run in your project root folder 
```
yarn add --dev babel-eslint eslint eslint-config-airbnb-base eslint-plugin-import eslint-plugin-vue
```
* [eslint](https://github.com/eslint/eslint) - tool for identifying and reporting on patterns found in ECMAScript/JavaScript code.
* [babel-eslint](https://github.com/babel/babel-eslint) - ESLint's default parser and core rules only suppport the latest final ECMAScript standard and do not support experimental (such as new features) and non-standard (such as Flow or TypeScript types) syntax provided by Babel. babel-eslint is a parser that allows ESLint to run on source code that is transformed by Babel.
* [eslint-config-airbnb-base](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb-base) - AirBnb eslint rules. This package provides Airbnb's base JS .eslintrc (without React plugins) as an extensible shared config.
* [eslint-plugin-import](https://github.com/benmosher/eslint-plugin-import) - This plugin intends to support linting of ES2015+ (ES6+) import/export syntax, and prevent issues with misspelling of file paths and import names. All the goodness that the ES2015+ static module syntax intends to provide, marked up in your editor.
* [eslint-plugin-vue](https://github.com/vuejs/eslint-plugin-vue) - This plugin allows us to check the `<template>` and `<script>` of `.vue` files with ESLint.

2. Configure ESLint. Create a file in the root folder called `.eslintrc` OR under the `eslintConfig` key in [packages.json](https://eslint.org/docs/user-guide/configuring) with the following config. Note: You can change [the rules](https://eslint.org/docs/rules/) based on project preferences
```json
{
  "env": {
    "browser": true,
    "es6": true,
    "node": true
  },
  "parserOptions": {
    "parser": "babel-eslint"
  },
  "extends": [
    "airbnb-base",
    "plugin:vue/recommended"
  ],
  "rules": {
    "import/no-unresolved": "off",
    "import/prefer-default-export": "off",
    "no-underscore-dangle": "off",
    "no-param-reassign": "off"
  }
}
```
3. Recommended: Configure VSCode and install [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur).
```json
.vscode/settings.json

{
  "editor.formatOnSave": false,
  "javascript.format.enable": false,
  "eslint.autoFixOnSave": true,
  "eslint.alwaysShowStatus": true,
  "eslint.options": {
    "extensions": [
      ".html",
      ".js",
      ".vue",
      ".jsx"
    ]
  },
  "eslint.validate": [
    {
      "language": "html",
      "autoFix": true
    },
    {
      "language": "vue",
      "autoFix": true
    },
    {
      "language": "javascript",
      "autoFix": true
    },
    {
      "language": "javascriptreact",
      "autoFix": true
    }
  ],
  "editor.minimap.enabled": false
}
```