# Add a Package Manager
Set up NPM to manage JavaScript packages such as frameworks and libraries.

1. Install NPM on your computer.  
   - Set it up to use from command prompt.
2. Open a command prompt to your project's root directory.
   - By adding an external tool in Visual Studio, you can set up a menu item to open such a command prompt:
        - Title: Command Prompt
        - Command: C:\WINDOWS\system32\cmd.exe
        - Arguments: /k "C:\Program Files\nodejs\nodevars.bat"
        - Initial directory: $(ProjectDir)
        - (This assumes NodeJS and NPM are installed.)