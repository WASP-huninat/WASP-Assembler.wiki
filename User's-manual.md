# How To Create a custom Assembly definition file

Go to your temp Folder and search for WASP-Assempler or use the provided Path
> %LOCALAPPDATA%\Temp\WASP-Assembler

now create a new Text Document and change the file extension to .json

# How to write the custom Assembly definition file
Write it as specifid below

## begin of the File
* **{**

## Header Information
* "Instruction_Bits": "16", 
> replace the 16 by your instruction Bit Count
* "Most_Significant_Bit": "left",
> sets if the highest bit is left or right

## Add Assembly Instructions
* "Assembly_Instuctions": [
1. {
2. "Assembly_Mnemotic": "",
> write the Instruction Mnemonic inside the ""  
> **Keep in mind that this is not case sensitiv**
3. "Parameter_Order": [],
> this Specifies the Order of the Parameters and their length written as "_Character Length_" without the space inbetween
4. "Binary": ["","","","","","","","","","","","","","","",""]
> write a **""** for every bit defined in the header as **"Instruction_Bits"** inside the [] and write a **,** inbetween

> write only one Character inside the **""** and it needs to be specified in the list below
5. }

> add a **,** to the end if you need to add more Instuctions and repeat step 1 - 5

## End Of the file
* ]
* }

### Possible values for a **"Binary"** element
* Value; Description
* "0"; Off
* "1"; On
* "X"; Source 1
* "Y"; Source 2
* "Z"; Destination
* "I"; Immediate
* "A"; Address
* "2" - "9"; User defined

> you could also use the chars where i wrote a Description for other stuff **excluding "0" and "1" because these are fixed values**

## Example json file
1. {
1. "Instruction_Bits": "16",`
1. "Most_Significant_Bit": "left",`
1. "Assembly_Instuctions": [`
1. {
1. "Assembly_Mnemotic": "NOP",
1. "Parameter_Order": [],
1. "Binary": ["0","0","0","0","0","0","0","0","0","0","0","0","0","0","0","0"]
1. },
1. {
1. "Assembly_Mnemotic": "JMP",
1. "Parameter_Order": ["A5"],
1. "Binary": ["0","0","0","0","0","1","0","0","0","0","0","A","A","A","A","A"]
1. },
1. {
1. "Assembly_Mnemotic": "ADD",
1. "Parameter_Order": ["Z3","Y3","X3"],
1. "Binary": ["0","0","0","0","1","1","1","Z","Z","Z","X","X","X","Y","Y","Y"]
1. },
1. {
1. "Assembly_Mnemotic": "",
1. "Parameter_Order": [],
1. "Binary": ["","","","","","","","","","","","","","","",""]
1. }
1. ]
1. }


# Write the Assembly code in the WASP-Assembler window
when you write inside the **Assembly code Text Box** you have multiple Possibility's to write the Value

## Possible Values

* Integer number = # number
> example: #1
* Binary number = binary number
> example: 0001

> Hex will come in the future





