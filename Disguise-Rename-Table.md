# Enabling Rename Table
* In d3Manager Right click on the Project folder and open `Advanced Project Settings`
* Scroll to the bottom and on the first empty line type `isRenameTableEnabled`

# Adding Tables
## Creating a Search Table
* Create a new text document and in that document list how the base files are named
  * This will be the example `Search Table`
```
&JackieSiegel
&DavidSiegel
```
* Save this file into `objects` `table`  
  * In this example it will be saved as `QOV-02 Characters_v001`
* Create a new text document and in that document list how the base files are named
  * In my example each file will have the following names at the end of the file
  * This will be the `Search Table`

## Creating a Replace Table
* Create a new text document and in that document list how the other files are named
  * In my example each file will have the following names at the end of the file
  * This will be the `Replace Table`
```
---JackieSiegel---
=KChenoweth
=SRScott
=RNixon
---DavidSiegel---
=FMAbraham
=CGurr
=SDerosa
```
* Save this file into `objects` `table`  
  * In this example it will be saved as `QOV-02 Actors_v001`
* Right click on both of these files and select `Properties`
  * check Read-Only towards the bottom

***These text files need to be saved onto all disguise servers***

# Configuration inside of Disguise
* Open up the d3 Project and right click `d3` in the top left corner
* Under `Advanced` left click `Edit rename table`
* Set the Search table to the file you created
  * In this example it would be `QOV-02 Characters_v001`
* Set the Replace table to the file you created
  * In this example it would be `QOV-02 Actors_v001`
* For connivence hold `Ctrl` and click on the `X` to pin this table open. 
* Once that is done under replacements you should be able to set which actor is playing what role.

# File Delivery
* Files naming is critical for this all to work correctly
* There needs to be a "Base" file that is the file will be used for the search part of the function
  * `205-030-CH02-WatchInterview&JackieSiegel_v01`
* There needs to be an actor specific file that is the file will be used for the replace part of the function
  * `205-030-CH02-WatchInterview=KChenoweth_v001`
  * `205-030-CH02-WatchInterview=SRScott_v001`
  * `205-030-CH02-WatchInterview=RNixon_v001`  

**Note that version numbers, Clip starts or ends, and loops are asses specific so anything set on an idividaul asset will not be applied to the other actors files**



# Content Programming
* Add a video layer
* In the video layer program in the file that is named to match the search function
  * `205-030-CH02-WatchInterview&JackieSiegel_v01` in our example
* When you change the replacement table to match any other actors name will you see that the content is automatically changed to match

**If a replacement is not found disguise will default back to the base content programmed in**

# Troubleshooting
* Ensure the files are all placed within the same sub-folders as the base file
* Ensure the content is named exactly the same
  * The only parts of the file names that can differ are the search and replace tags and the version number
* Ensure the file extensions match
  * While disguise will swap between .tif or .mov based on the highest version number this will not work correctly with the rename table and they all need the same file extension from the beginning
  * If they do differ you will need to delete the files with the incorrect file extensions from all servers
  * Re-open disguise
  * Clear missing Media
  * Re-import the files with the corrected file extension


[Youtube Reference Video by Chet Miller](https://www.youtube.com/watch?v=e7Jfte4at3I)