## 1. Introduction

This document serves as the complete definition of Google's coding standards for source code in the Java™ Programming Language. 
Like other programming style guides, the issues covered span not only aesthetic issues of formatting, but other types of conventions or coding standards as well. However, this document focuses primarily on the hard-and-fast rules that we follow universally, and avoids giving advice that isn't clearly enforceable (whether by human or tool). 

### 1.1 Terminology notes

In this document, unless otherwise clarified:

1. The term class is used inclusively to mean an "ordinary" class, enum class, interface or annotation type (@interface).
2. The term comment always refers to implementation comments. We do not use the phrase "documentation comments", instead using the common term "Javadoc."

Other "terminology notes" will appear occasionally throughout the document.

### [2. Source file basics](https://github.com/Geisonszo/TecProg-Emergo/wiki/Source-file-basics)

### [3. Source file structure](https://github.com/Geisonszo/TecProg-Emergo/wiki/Source-file-structure)

### [4. Formatting](https://github.com/Geisonszo/TecProg-Emergo/wiki/Formatting)

### [5. Naming](https://github.com/Geisonszo/TecProg-Emergo/wiki/Naming)

### [ 6. Programming Practices](https://github.com/Geisonszo/TecProg-Emergo/wiki/Programming-Practices)

### [7. Javadoc](https://github.com/Geisonszo/TecProg-Emergo/wiki/Javadoc)

  


##  NOTES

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


