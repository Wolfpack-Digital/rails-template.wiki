When developing frontend in rails application you have two options: `sprockets` or `webpacker`. Starting from rails 5.1+ we recommend to use [webpacker](https://github.com/rails/webpacker)

# Vue
### Setup
```
# Rails 5.1+
rails new myapp --webpack=vue
# OR
bundle exec rails webpacker:install:vue
```

For more information check [this guide](https://github.com/rails/webpacker#vue)

## ESLint

1. `yarn install --dev babel-eslint eslint eslint-config-airbnb-base eslint-plugin-import eslint-plugin-vue`
2. Create a file in the root folder called `.eslintrc` and add the following config:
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
3. Also we recommend adding this to your VSCode settings(`.vscode/settings.json`) and install [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
```json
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
  }
}
```
