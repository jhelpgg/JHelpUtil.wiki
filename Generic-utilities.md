# Generics utilities

## Hash code

[jhelp.uti.HashCode](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/HashCode.java)

Is class that help for compute hash code. Simple example : 
    
    package com.example

    import jhelp.util.Hashcode;

    public class Example
    {
        private int counter;
        private String information;
        
        public Example()
        {
        }
        
        // ...
        
        @Override
        public int hashcode()
        {
            return Hashcode.computeHashCode(this.counter, this.information);
        }
    }

## Utilities

[jhelp.util.Utilities](https://github.com/jhelpgg/JHelpUtil/blob/master/src/jhelp/util/Utilities.java)

In this class, has the name indicates, you can find some utilities. Look code and Javadoc to have the list and explanation. 
