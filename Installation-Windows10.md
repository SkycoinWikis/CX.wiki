![CX](../../Images/blob/master/headers/cx.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**CX**](./) » **GETTING STARTED** » **INSTALLATION WINDOWS10**

# Windows 10 Installation
You have got two options to install CX on Windows.
1. [Binary Releases](#binary-releases) - Fast and safe Installation
2. [Compiling from Source](#compiling-from-source) - better to customize your cx-options, also necessary for CX-Chains

## Binary Releases
1. Download the latest version of cx.exe from [https://github.com/skycoin/cx/releases](https://github.com/skycoin/cx/releases)
2. Unzip into the destination folder you want to have your CX-files.
  *For example:  D:\Programs\CX*
3. Setup Environment Variables to get access to your cx.exe through the terminal:

    Press <kbd>WIN</kbd> + <kbd>R</kbd>, type in **C:\Windows\System32\systempropertiesadvanced.exe** and hit <kbd>ENTER</kbd>\
    Search for *Path* in 'User variables for User', select it and press Edit.\
    Make a new environment variable with the path, depending on your destination folder. Here *D:\Programs\CX*
    <img src="https://raw.githubusercontent.com/SkycoinWikis/CX/master/Tutorials/Programming%20Tools/VS_Code_Highlighting.jpg"         width="900">

4. Check your installation like [described here](#check-installation)

5. To update your CX-Installation just get the latest cx.exe and replace the old one.
    
## Compiling from Source
1. Get the latest version of Go from [https://golang.org/dl/](https://golang.org/dl/) and install it.

2. After the installation change the Environment Variables like described in the next steps:

   2.1 Press <kbd>WIN</kbd> + <kbd>R</kbd> and type in **C:\Windows\System32\systempropertiesadvanced.exe**

   2.2 Select the **GOPATH** variable and change it's value to:
       
       %USERPROFILE%\go

   2.3 Make a new variable called **CXPATH** with the value: 
       
       %USERPROFILE%\go\src\github.com\skycoin\cx
       

   2.4 Make a new variable called **GOBIN** with the value: 
        
        %USERPROFILE%\go\bin
        

3. Get the latest version of the github cx-repository

   3.1 Press <kbd>WIN</kbd> + <kbd>R</kbd>, type in cmd.exe and hit <kbd>ENTER</kbd>

   3.2 get github repo by typing in:
   ````cmd
   mkdir -p %GOPATH%\src\github.com\skycoin\
   cd %GOPATH%\src\github.com\skycoin\
   git clone https://github.com/skycoin/cx.git
   ````

   3.2 To install cx type in:
   ```cmd
   cd %CXPATH%
   cx-setup.bat
   ```

4. Check your installation by typing in:
   ```cmd
   cd %CXPATH%
   cx tests\main.cx ++wdir=tests ++disable-tests=issue
   ```

5. To update your CX-Installation just run ```cx-setup.bat``` again

## Check Installation

1. Open Terminal with <kbd>WIN</kbd> + <kbd>R</kbd> and type in **cmd.exe**

2. Type in **cx -v**

3. The output should look like this:
   ```CX version X.X.X``` 
   (the X depends on the version you installed)

## Hello World!

To check our Installation with something more than a version output we will now make a cx-file to print out 'Hello World!'

1. Make a **new text-file** in the location where your cx.exe is and rename it to **hello-world.cx**

2. Open the file with Editor and type in the following:
   ```go
   package main

   func main () {
        str.print("Hello World!")
   }
   ```
   <kbd>Ctrl</kbd> + <kbd>S</kbd> and close

3. Open Terminal with <kbd>WIN</kbd> + <kbd>R</kbd> and type in **cmd.exe**

4. Move to the direction where your **hello-world.cx** is and type in **cx hello-world.cx**
   or just drag and drop your file into the terminal after typing in **cx** followed by a **Space**
   <img src="https://raw.githubusercontent.com/SkycoinWikis/CX/master/Tutorials/Programming%20Tools/VS_Code_Hello-World.jpg"         width="900">

## Next Step
The next step should be to search for a tool / development environment that fits you to code as easy as possible.
Have a look into [Programming Tools](https://github.com/4rchim3d3s/cx/wiki#programming-tools) to find your favorite Code Editor.