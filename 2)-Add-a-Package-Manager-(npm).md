# Add a Package Manager (npm)
Set up npm to manage JavaScript packages such as frameworks and libraries.

1. Install npm on your computer.  
   - Set it up to use from command prompt.
2. Create a package.json npm configuration file in your project's root directory.
   - The package.json in this repository includes packages for Webpack, with SASS and React (ES6) transpiling modules.
   - To create a default package.json:
      1. Right click on your project, Add > New Item.
      2. Find and select the _npm Configuration File_ template.
      3. Click Add.
3. Open a command prompt to your project's root directory.
   - By adding an external tool in Visual Studio, you can set up a menu item that will open such a command prompt:
        - Title: Command Prompt
        - Command: C:\WINDOWS\system32\cmd.exe
        - Arguments: /k "C:\Program Files\nodejs\nodevars.bat"
        - Initial directory: $(ProjectDir)
        - (This assumes NodeJS and npm are installed.)
4. From the command prompt, run: `npm install`
   - A _node_modules_ folder will be created in the project root directory, which will contain your npm packages, as defined in _package.json_.

## Installing npm Packages
Search for npm packages at: [https://npmsearch.com/](https://npmsearch.com/)

To install a package used in development: `npm i -D <package-name>`  
To install a package used in your application: `npm i -S <package-name>`