# Configuring Polybar

Before we start talking about using polybar, wee need to discuss the basic format of the modules we will be using.

The first one is a script module.

```[module/script] 
type = custom/script
#The command that will be shown as %output%
exec = find | wc -l 
#Shows text, that should give you the output of the command in exec. 
label %output:0.60:...%
```

This is the basic format of making a script.


Now for a basic custom text module, which allows you to display any text/glyph.

```[module/text]
type = custom/text
#What the text will be
content = this is text.

#Runs a command based off if you right or left click.
click-left = kitty
click-right = htop
```

This is a basic example of making a custom text module.

SO now, how do we use this in the process of making a module? Well now that we know how to, let's cover the modules used in the rice.

# Modules

**User** 

```[module/user]
type=custom/script 
exec = dpkg -l | grep -c '^ii' 

tail = false

interval = 1 

label =  %output:0:15:-%

click-left = kitty -e htop
click-right = kitty -e ./.install 
```
This command tells me the number of packages I have, to see the number of lines in an output, just use the pipe wc -l.

**Whoami**

```[module/whoami]
type = custom/script 
exec = whoami 

label =  %output:0:60:...%

click-right = thorium-browser https://github.com/Jimmytalksalot
click-left = kitty -e ./.terminal
```

Opens my social media when I click on it, and also shows me my user with the command, whoami.

**Wifi**
```[module/wifi]
type=custom/text
content= 󰣇 
click-left= rofi -show window
label-foreground = ${colors.primary}
font=1
click-right=rofi -show drun
```
It has a cool icon, and allows me to show most of my rofi modes. It's not related to wifi though...

**Brew [Flatpak]**

```[module/brew]
type = custom/script
exec = flatpak list | wc -l   


label =  %output:0.69:...%

interval = 1

click-left = thorium-browser https://www.youtube.com/
click-right = thorium-browser https://flathub.org/
```
Allows me to access my most used sites, and see how much flatpak packages I have.

**Battery**

```[module/battery]
type = internal/battery
battery = BAT0
adapter = AC
full-at = 98
poll-interval = 30

label-charging = "%percentage%%"
label-discharging = "󰁹%percentage%%"
label-full = "󰁹%percentage%%"
label-low = "󰁹%percentage%%"

format-charging = <label-charging>
format-discharging = <label-discharging>
format-full = <label-full>
format-low = <label-low>
font=2 
```
This module shows the battery of your PC, if you use a laptop.

**Trash**

```[module/trash]
type = custom/script 
exec = trash-list | wc -l 
label =  %output:0.60:-%
interval = 1 
click-left = trash-empty
click-right = 
```

Using the app, trash cli, I can use this module to empty it when I click on it. And show me how much is in my trash too.


**Uptime**

```[module/uptime]
type = custom/script 
exec = uptime -p 
label = 󱑁 %output:0.60:...% 
interval = 1
```

Shows me how long my PC has been running, useful if I need to know when to reboot.