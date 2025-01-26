# How To create a custom assembly definition file

Go to your temp folder and search for WASP-Assembler or use the provided path
> %LOCALAPPDATA%\Temp\WASP-Assembler

Now create a new text document and change the file extension to .json

# How to write the custom assembly definition file
Write it as shown below

## Beginning of the file
* **{**

## Header information
* "Instruction_Bits": "16", 
> replace the 16 with your instruction bit count
* "Most_Significant_Bit": "left",
> set whether the most significant bit is left or right

## Label Settings
* "Label_Convert_To" : {
* "Address_Bits": 5,
> replace 5 by your Count Of All Address Bits
* "Additional_Instructions": [],
> Write something inside the **[]** only if another op is needed before the JMP\
> as "_the name of the assembly_Mnemotic_", currently you can only do one op before the jump.\
> example:\
> **"Address_Bits": 10**\
> **"Additional_Instructions": ["JMP"]** 
* },

## Add assembly instructions
* "Assembly_Instructions": [
1. {
2. "Assembly_Mnemotic": "",
> Write the assembly mnemonic inside the ""\
> **Note in mind that this is not case sensitive and do not use spaces.**
3. "Parameter_Order": [],
> This specifies the order of the parameters and their length, written as "_character length_" without the  whitespace in between.
4. "Binary": ["","","","","","","","","","","","","","","",""]
> Write a **""** for each bit defined in the header as **"Instruction_Bits"** inside the [] and write a **,** in between.\
> Write only one character inside the **""** and it must be specified in the list below
5. }

> Add a **,** at the end if you need to add more instructions and repeat steps 1 - 5

## End of file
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
* "2" - "9"; user defined

> You can also use the chars where I wrote a description for other stuff **except "0" and "1" because they are fixed values.**\
> If you need more values, you can use other letters from the ASCII character set.

## Example json file
1. {
1. "Instruction_Bits": "16",
1. "Most_Significant_Bit": "left",
1. "Label_Convert_To" : {
1. "Address_Bits": 5,
1. "Additional_Instructions": ["JMP"],
},
1. "Assembly_Instructions": [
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

You can also find it in your temp folder as well. **Note that this file will be overwritten every time you start the assembler**.
> %LOCALAPPDATA%\Temp\WASP-Assembler\Example.json

# Write the assembler code in the WASP-Assembler window.
When writing in the **Assembly code text box** you have several possibilities to write the value.

## Possible values

* Integer number = # number
> Example: #1
* Binary number = Binary number
> Example: 0001

# Syntax of assembly code
It is **not** case sensitive.

## With one parameter
Assembly_Mnemotic Parameter

## With more parameters
Assembly_Mnemotic Parameter(1), Parameter(2),... Parameter(n)