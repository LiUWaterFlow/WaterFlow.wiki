To compile on Mac OSX 10.10.5

Firstly, copy the framework SDL2.framework provided in TSBB11/lib/ to /Library/Frameworks/
suggested command is cp -R TSBB11/lib/SDL2.framework /Library/Frameworks/

Change directory to TSBB11, with cd TSBB11 and then run: mkdir obj followed by make. 
For future recompilations a simple make will suffice.

The program can be run by typing ./bin/Waterflow in the terminal from the TSBB11 folder.


Make clean will removes the object files from the obj folder.