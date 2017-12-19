# Why edit job configuration
Job configuration allow you to control hundreds of parameters, which cannot be changed with GUI. To edit job configuration, click on job status icon and scroll page down to config editor. You can change anything and add new configuration lines, but be aware that this can lead to errors, you will find them in MGen warnings log on job page.

# Configuration file syntax
Assign values to parameters:  
> some_parameter = 1  
> another_parameter = "ABC"

Start your comments with # sign:  
> \# This whole line is just a comment  
> some_parameter = 1 # This is a comment for this parameter

# What to change in job configuration
1. Most simple and stable way is just to change values of parameters which already exist in your job config. We tried to put most important parameters in so that it is easy for you to change them. Read comments for each parameter:
> show_correct_hatch = 1 # Set to 1 to mark corrected notes with hatch  

2. If needed parameter is not in your config, go to default config of your algorithm and see if there are parameters that you need (click "Example and include configs" button under job config, click your algorithm and go to include folder).

# Job config editor keyboard shortcuts

- Ctrl-F / Cmd-F  
Start searching  
- Ctrl-G / Cmd-G  
Find next  
- Shift-Ctrl-G / Shift-Cmd-G  
Find previous  
- Shift-Ctrl-F / Cmd-Option-F  
Replace  
- Shift-Ctrl-R / Shift-Cmd-Option-F  
Replace all  
- Alt-F  
Persistent search (dialog doesn't autoclose, enter to find next, Shift-Enter to find previous)  
- F11  
Toggle full screen  
- Esc  
Exit full screen  
