### [1. Introduction](https://github.com/Geisonszo/TecProg-Emergo/wiki/Introduction)

### [2. Source file basics](https://github.com/Geisonszo/TecProg-Emergo/wiki/Source-file-basics)

### [3. Source file structure](https://github.com/Geisonszo/TecProg-Emergo/wiki/Source-file-structure)

### [4. Formatting](https://github.com/Geisonszo/TecProg-Emergo/wiki/Formatting)

### [5. Naming](https://github.com/Geisonszo/TecProg-Emergo/wiki/Naming)

### [ 6. Programming Practices](https://github.com/Geisonszo/TecProg-Emergo/wiki/Programming-Practices)

### [7. Javadoc](https://github.com/Geisonszo/TecProg-Emergo/wiki/Javadoc)

  


##  NOTES

* **IF / ELSE** 

When an else statement is a empty block, leave a comment.
Example:

    if (medicalRecord != null) {

          medicalRecord.setClass(ConfigController.this, MedicalRecordsController.class);
          startActivity(medicalRecord);
          finish();
        } else {

          // Nothing to do
        }


* **NEW BLOCK**

Each time a new block or block-like construct is opened, one line is left in blank before the code block.
Example:
    
    public void setLatitude(Double latitude) {
        this.latitude = latitude;
    }

    public Double getLongitude() {
        return longitude;
    }


**All variables in a single block.**

    double smaller = 99999;
    int position = 0;

    for (int aux = 0 ; aux < closestHealthUnit.size() ; aux++) {

      if (closestHealthUnit.get(aux).getDistance() < smaller) {

        smaller = closestHealthUnit.get(aux).getDistance();
        position = aux;
      } else {

        /** nothing to do*/
      }
    }


