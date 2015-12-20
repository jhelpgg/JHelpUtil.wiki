# Dynamic compiler tool

The aim here is to be able generates code dynamically. And combined with class loader, load it dynamically.

NOTE : For its works, you need to link to your project **tools.jar** its a jar from **JDK** that contains tools for compile.

## [jhelp.util.compiler.Compiler](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/compiler/Compiler.java)

Its a helper for compile.

By example : 

    //...
    String message = ...
    String code = UiltText.concatenate(
        "package com.example.dynamic;",
        "public class MyDynamicRunnable implements Runnable",
        "{",
            "public MyDynamicRunnable()",
            "{",
            "}",
            "public void run()",
            "{",
                "System.out.println(\"",message,"\");",    
            "}",
        "}"
    );
    File directory = Compiler.compil("com.example.dynamic.MyDynamicRunnable", code);
    
Inside the computed directory, you will find the compiled class. you can then load the class with a class loader and create instance with reflexion.