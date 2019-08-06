#### What is it for: @TODO
#### When to create: @TODO
#### Motivation of Creation: @TODO
#### Based on: The Studies [A03](https://github.com/yuryalencar/Teasy/wiki/Study-Selection), [A63](https://github.com/yuryalencar/Teasy/wiki/Snowballing:-Study-Selection) and, [A36](https://github.com/yuryalencar/Teasy/wiki/Snowballing:-Study-Selection)
--------------------------------------
## Definition
```
                                DECLARATION FILE

VIEW: <Insert Page Name, must be a unique name>

VERIFIER ELEMENT: <Insert Verifier Element Name>
   ID: <Insert Element ID / OPTIONAL>
   XPATH: <Insert Element XPATH / OPTIONAL>
   CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
   TEXT PRESENT IN ELEMENT: <Insert Text present in Element / OPTIONAL>
<...>

ACTION: <Insert Action Name>
   OBJECTIVE: <Insert Action Objective>
   NEXT VIEW AFTER ACTION: <Choose of the next View>
   VIEW ELEMENT TO VERIFY: <Choose of the specific Element to verify / OPTIONAL>
   ELEMENT TO ACTIVE ACTION:
      ID: <Insert Element ID / OPTIONAL>
      XPATH: <Insert Element XPATH / OPTIONAL>
      CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
      IS CLICKABLE: <Yes or No>
      CONTAINS SHORTCUTS: <Yes or No>
         FOR USE COMBINATIONS BUTTON YOU CAN INSERT USE THE + SYMBOL
         WHICH KEYBOARD BUTTON TRIGGERS THE ACTION: <Insert buttons>
<...>

DATA FOR ACTION: <Choose Action Declared>
   ELEMENT TO RECEIVED DATA:
      ID: <Insert Element ID / OPTIONAL>
      XPATH: <Insert Element XPATH / OPTIONAL>
      CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
      INSERT EQUIVALENCE PARTITION: <Yes or No>
         VALID DATA: <Insert Equivalence Partitioning>   // CASE NO
         INVALID DATA: <Insert Equivalence Partitioning> // CASE NO

         INSERT SPECIFIC VALID DATA: <Insert specific data for Element>   // CASE YES
         INSERT SPECIFIC INVALID DATA: <Insert specific data for Element> // CASE YES
   <...>

<...>
      
```
--------------------------------------
## Example of use
@TODO
@TODO