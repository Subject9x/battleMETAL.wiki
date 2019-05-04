# How To: Compile Game code
## Primer from insideqc.com
http://www.insideqc.com/qctut/started.shtml

## iD1 directory structure
\\\<path>\\\<to>\\\<game>\\\
      [.exe, .dll, etc]
      \id1\ -> holds ALL game assets
          .pak3 etc

## 1) Create Source Code Folder in \iD1\
+ Name this folder anything you'd like, I used 'qc'
+ Clone the 'Master' branch of this repo to the 'qc' folder.

## 2) Inside 'qc' you will see the .exe called:
+ fteqcc.exe, this is the quake C compiler.

## 3) Double Left Mouse Button Click the fteqcc.exe
+ This will open the exe and show you the compiler's UI
+ click the 'Compile' button to compile code.

## 4) Compiled code is placed in a file called 'progs.dat'
+ this is the 'server' code for the game, and is housed in /iD1/
+ to compile the Menu System, see the /iD1/qc/menu/ folder (menu.dat)
+ to compile the mission briefing menus, see the /iD1/qc/client/ folder (csqc.dat)