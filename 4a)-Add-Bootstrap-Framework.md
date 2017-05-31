# Configuring Your Project To Use The Bootstrap Framework
In step 3, we already configured Webpack to transpile SASS style sheets into CSS. With this in place, we can now add the Bootstrap framework to the project.

## Adding the Bootstrap files
1. Download Bootstrap SASS.
   - [http://getbootstrap.com/getting-started/](http://getbootstrap.com/getting-started/)
   - Extract the _assets_ folder from the downloaded archive. Because we're using webpack, we don't need any of the other files.
2. Copy the contents of the _stylesheets_ folder into the _/src/styles/_ folder in your project.
   - Exclude the files with the -compass, -mincer, and -sprockets suffixes.
3. Copy the _fonts_ and _javascripts_ folders into the _/src/_ folder in your project.
   - Exclude the _bootstrap.min.js_ and _bootstrap-sprockets.js_ files from the _javascripts_ folder.

## Setting Up Your Website to Use Bootstrap
1. Add `import './styles/_bootstrap.scss';` to _index.js_.
2. Add `import './javascripts/bootstrap.js';` to _index.js_.
3. Run Webpack to generate the site assets in wwwroot.
   - From command prompt: `npm run build`.
4. In the `<head>` section of your __Layout.cshtml_ page, add a reference to the _index.css_ stylesheet output by Webpack.
   - `<link href="~/dist/styles/index.css" rel="stylesheet" />`
5. Just above the closing `</body>` tag of your __Layout.cshtml_ page, add a reference to the _index.js_ stylesheet output by Webpack.
   - `<script src="~/dist/index.js"></script>`
   - I actually place this just above `@RenderSection("Scripts", required: false)`.

## Configuring a Bootswatch Theme
1. Choose a Bootswatch theme from [https://bootswatch.com/](https://bootswatch.com/).
2. Download the __bootswatch.scss_ and __variables.scss_ files for the chosen theme.
   1. Copy these file into the _/styles/bootswatch/_ folder in your project (you'll have to create this folder).
   2. Rename the __bootswatch.scss_ file with a suffix indicating the name of the theme (e.g. __bootswatch-flatly.scss_).
3. Edit __bootstrap.scss_ to use the Bootswatch theme files.
   1. Edit the line that imports the default variables file to import the Bootswatch variables file.
      - `@import "bootswatch/variables";`
   2. Add an import statement to the Bootswatch file at the end (changing the suffix as needed).
      - `// Bootswatch theme`  
         `@import "bootswatch/bootswatch-flatly";`
4. Run Webpack, then run the project to test that everything is working as expected.