#### What is it for: @TODO
#### When to create: @TODO
#### Motivation of Creation: @TODO
#### Based on: The Studies [A03](https://github.com/yuryalencar/Teasy/wiki/Study-Selection), [A63](https://github.com/yuryalencar/Teasy/wiki/Snowballing:-Study-Selection) and, [A36](https://github.com/yuryalencar/Teasy/wiki/Snowballing:-Study-Selection)
--------------------------------------
## Syntax
```
                                DECLARATION FILE

VIEW: <Insert Page Name, must be a unique name>

VERIFIER ELEMENT: <Insert Verifier Element Name>
   ID: <Insert Element ID / OPTIONAL>
   XPATH: <Insert Element XPATH / OPTIONAL>
   CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
   IS A TEMPORARY ELEMENT: <Yes or No> 
   TEXT PRESENT IN ELEMENT: <Insert Text present in Element / OPTIONAL>
<<...>>

ACTION: <Insert Action Name>
   OBJECTIVE: <Insert Action Objective>
   NEXT VIEW AFTER ACTION: <Choose of the next View>
   VIEW ELEMENT TO VERIFY IN VALID FLOW: <Choose of the specific Element to verify / OPTIONAL>
   VIEW ELEMENT TO VERIFY IN INVALID FLOW: <Choose of the specific Element to verify / OPTIONAL>
   ELEMENT TO ACTIVE ACTION:
      ID: <Insert Element ID / OPTIONAL>
      XPATH: <Insert Element XPATH / OPTIONAL>
      CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
      IS CLICKABLE: <Yes or No>
      CONTAINS SHORTCUTS: <Yes or No>
         WHICH KEYBOARD BUTTON TRIGGERS THE ACTION: <Choose Buttons> // CASE YES
<<...>>

BLOCK ACTION: <Insert Block Action Name>
   ACTION: <Insert Action Name>
      OBJECTIVE: <Insert Action Objective>
      NEXT VIEW AFTER ACTION IN VALID FLOW: <Choose of the next View>
      NEXT VIEW AFTER ACTION IN INVALID FLOW: <Choose of the next View>
      VIEW ELEMENT TO VERIFY IN VALID FLOW: <Choose of the specific Element to verify / OPTIONAL>
      VIEW ELEMENT TO VERIFY IN INVALID FLOW: <Choose of the specific Element to verify / OPTIONAL>
      ELEMENT TO ACTIVE ACTION:
         ID: <Insert Element ID / OPTIONAL>
         XPATH: <Insert Element XPATH / OPTIONAL>
         CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
         IS CLICKABLE: <Yes or No>
         CONTAINS SHORTCUTS: <Yes or No>
            WHICH KEYBOARD BUTTON TRIGGERS THE ACTION: <Choose Buttons>
   <<...>>
<<...>>

DATA FOR ACTION: <Choose Action Declared>
   ELEMENT TO RECEIVED DATA:
      ID: <Insert Element ID / OPTIONAL>
      XPATH: <Insert Element XPATH / OPTIONAL>
      CLASS CSS: <Insert Element CLASS CSS / OPTIONAL>
      INSERT EQUIVALENCE PARTITION: <Yes or No>
         VALID DATA: <Insert Equivalence Partitioning>   // CASE YES
         INVALID DATA: <Insert Equivalence Partitioning> // CASE YES
         <<...>>

         INSERT SPECIFIC VALID DATA: <Insert specific data for Element>   // CASE NO
         INSERT SPECIFIC INVALID DATA: <Insert specific data for Element> // CASE NO
   <<...>>

<<...>>
      
```
--------------------------------------
## Example of use
@TODO
@TODO