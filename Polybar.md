# Configuring Polybar

Before we start talking about using polybar, wee need to discuss the basic format of the modules we will be using.

The first one is a script module.

```[module/script] 
#The command that will be shown as %output%

exec = find | wc -l 
#Shows text, that should give you the output of the command in exec. 
label %output:0.60:...%``` 

**This is the basic formatting for making a script**