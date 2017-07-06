This is a quick guide on how to get up and running in your environment, using your own specific settings.  
A better method would be to use the [[Configuration Tool|QA Settings Configuration Tool]].

# Settings File
1. First, make a copy of the **default-settings.ini** file in the **settings** folder
2. Rename this copy to anything you like.  Let's use **abcxyz.ini**
3. Edit **abcxyz.ini** using your favourite text editor.
4. Open up the **QA Checks - User Guide.pdf** in the **documentation** folder
5. Using Appendix C starting on page 14 as a guide, make and changes you need to (keyboard and language settings would be the most common ones)
6. Save the file once done.

# Report Title - Company Name
1. To change the report title, change the 'reportCompanyName' value at the top of your settings file.

# Compile The Script
Since you have made some changes, you need to compile the script

1. Open up a PowerShell window
2. Change to the folder where you have downloaded the script files
3. Execute **`.\compile.ps1 -Settings abcxyz.ini`**

# All Done
When you are ready, run your newly compiled QA script.