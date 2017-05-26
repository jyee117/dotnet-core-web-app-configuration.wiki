# Configure Webpack
Set up Webpack for transpiling, bundling, and minification of front-end assets.  
[https://webpack.js.org/guides/get-started/](https://webpack.js.org/guides/get-started/)

1. Install Webpack via npm.
   - This is done if you used the package.json from this repository.
2. Create a webpack.config.js configuration file in your project's root directory.
   - The webpack.config.js configuration file included in this repository is set up for SASS and ReactJS.
   - To create a webpack.config.js:
      1. Right click on your project, Add > New Item.
      2. Find and select the _JavaScript File_ template.
      3. Name the file _webpack.config.js_
      4. Following the Webpack documentation (see above link), configure webpack as needed.
3. (Workflow opinion) Create an _src_ folder in your project's root directory to hold pre-compiled assets.
   - JSX files, SASS files, etc.
4. Run Webpack via npm scripts (configured in package.json).
   - Open an command prompt to the project's root directory, then run one of the following commands:
      - Standard build: `npm run build`
      - Watch build (rebuild on file change): `npm run build-watch`
      - Production build (minified scripts): `npm run build-production`
   - The webpack configuration file in this repository outputs files to a _dist_ folder in wwwroot.
      - You may want to add this folder to your .gitignore.