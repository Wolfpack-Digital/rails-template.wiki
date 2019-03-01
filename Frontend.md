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

## ESLint

1. Run in your project root folder 
```
yarn install --dev babel-eslint eslint eslint-config-airbnb-base eslint-plugin-import eslint-plugin-vue
```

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
  }
}
```