# Imagine PM-FR-9 Platinum MX
Route Command - `~XPOINT:D\#{$2};S\#{$1}\\`  
Port - `52116`  
Connect - `Every Send`

# Black Magic Smart Videohub
Route Command `VIDEO OUTPUT ROUTING:\n$2 $1\n\n`  
Port `9990`  
Connect - `Every Send`

`$1` Represents Input  
`$2` Represents Output  

## Setting BlackmagicMatrixSendDelay 

In d3Manager Right click on the Project folder and open `Advanced Project Settings`

Set the value of `blackMagicMatrixSendDelay` to match the corresponding values
* For the 3G-SDI or 6G-SDI models `0`
* For the 12G-SDI model `10`.
* For larger 12g Matrices higher values may be needed such as 20 for the 80x80

[Here's a tool to sent test commands outside of disguise](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
