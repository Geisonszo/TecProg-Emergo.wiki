# Introduction

This document serves as the complete definition of Google's coding standards for source code in the Java™ Programming Language. 
Like other programming style guides, the issues covered span not only aesthetic issues of formatting, but other types of conventions or coding standards as well. However, this document focuses primarily on the hard-and-fast rules that we follow universally, and avoids giving advice that isn't clearly enforceable (whether by human or tool). 

[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)

##  *NOTES

* IF / ELSE 

When an else statement is a empty block, leave a comment.
Example:

    if () {
 
    } else {
 
      // Nothing to do.
    }


* NEW BLOCK

Each time a new block or block-like construct is opened, one line is left in blank before the code block.
Example:

    void method1() {

      int variable2 = 42;
    }

    void method2() {
    
      String variable1 = "";
    }


All variables in a single block.

    String variable1 = "";
    int variable2 = 42;

    method1();
    method2();


