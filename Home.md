# Antimalware Scan Interface
 AMSI is implemneted by Java using C native method.

# Setup
c code is compiled by Developer command Prompt VS 2017. Before compiling amsiJNI.c file, copy following dependency files to local folder.
1. amsi.h

2. amsi.lib

amsi.h file can be found on location C:\Program Files (x86)\Windows Kits\10\Include\10.0.17134.0\um\
we can copy lib file from C:\Program Files (x86)\Windows Kits\10\Lib\10.0.17134.0\um\x64
if you dont find windows Kits folder then, you have to install windows 10 SDK. It can be downloaded form windows official site.

Developer command prompt vs 2017 is set 32 bit tool set as default. So we have to change to 64 bit.

$ cd C:\Program files(x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build

$ vcvarsall amd64

# Compile

first Java header file should be created to share JNI interface.

$ javac -h . AmsiJNIinterface.java

This will create AmsiJNIinterface.h and AmsiJNIinterface.class files. AmsiJNIinterface.h file should be include in .c file to compile JNI interface.

$ cl -I"%JAVA_HOME%\include" -I"%JAVA_HOME%\include\win32" /LD amsiJNI.c

(or)


$ cl -I"%JAVA_HOME%\include" -I"%JAVA_HOME%\include\win32" /c /Fo amsiJNI.obj amsiJNI.c

$ cl /LD amsiJNI.obj



 - This will generate amsiJNI.dll file. 

To run the java code,


$java AmsiJNIinterface

