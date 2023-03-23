Install Python 2.7  

If you want to use Python 3 instead, you have to change the Python file 'interpreter.py' in folder src\library\proplib  

Change line   

    if header == "exit\n":

to  

    if header == "exit()\n":  

The variable PATH must contain the path to the Python installation folder (e.g. C:\Python27)