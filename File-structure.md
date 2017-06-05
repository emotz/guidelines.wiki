# Example

```
kladovka
\_ .vscode
\_ e2e
 \\_ test
  \\\_ pageobjects
  \\\_ main.e2e.js
 \\_ .eslintrc.json
 \\_ wdio.conf.js
\_ frontend
 \\_ dist
 \\_ src
  \\\_ components
   \\\\_ kl-app.vue
   \\\\_ kl-app.js
  \\\_ index.html
  \\\_ style.css
 \\_ doc
 \\_ webpack.config.js
 \\_ .eslintrc.json
\_ backend
 \\_ src
  \\\_ rest.js
 \\_ test
  \\\_ url.rest
\_ domain
 \\_ src
  \\\_ db.async.proxy.js
 \\_ test
  \\\_ db.async.test.js
  \\\_ .eslintrc.json
\_ .eslintrc.json
\_ package.json
```

# Reasoning

There should be single `package.json` for a project, as well as single `.vscode` directory - managing sub-projects is kinda clunky and have issues when we need to edit several sub-projects simultaneously. The workflow is to open root directory in VSCode and work from there.