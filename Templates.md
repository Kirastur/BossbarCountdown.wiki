A template is a set of parameters  and actions which defines a BossbarContdown. The Template can then assigned to players to start the countdown.

## Color
    Color: <BarColor>
For a Bossbar, mincecraft does not allow any colors, only a limited subset is avail. A list of potential colors can be found in the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html). Default is GREEN.

## Style
    Style: <BarStyle>
Define the style of the bossbar (e.g. solid, segmented etc.). A list of potential syles can be found in the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarStyle.html). Default is SOLID.

## Flags
    Flags: <Space separated list of BarFlags>
Defines additional effects.  A list of potential Flags can be found in the[Spigot Javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarFlag.html). Default is no flags.

Annotation: Some flags seems only to work in special worlds.

## Title
    Title: <String>
Set the title of the Bossbar. The title can be changed at runtime using the `/bbcd settitle` command or the API. Default is an empty string.

## Left
    Left: <Numeric value of type double>
Define the left border of the bossbar. Default is "0.0".

## Right
    Right: <Numeric value of type double>
Define the right border of the bossbar. The _Left_ and _Right_ parametrs define the scale of the Bossbar.  Default is "1.0".

## Start
    Start: <Numeric value of type double>
Define the initial value that is assignd to the progress when the template is assigned to a player. If you design an normal countdown, this should the same as _Right_. Default is "1.0"

## Speed
    Speed: <Numeric value of type double>
Define the initial speed of the Countdown. Every tick (which is 1/20 of a second) the progress is incremented by this value. To decrement the progress simply use a negative value. Default is "-0.01". Together with the other defaults (Left=0, Right=1) the Bossbar will run for 100 ticks, which are 5 seconds.

## End
    End: <Numeric value of type double>
Define the goal the progress must reach to execute the final actions. Default is "0.0".

	AUTOSTART ("Autostart", "true"),
	AUTOSTART ("Autostart", "true"),
	SHOW ("Show", "true"),
	COMMAND ("Command", "");SPEED ("Speed", "-0.01"),
	END ("End", "0.0"),
	AUTOSTART ("Autostart", "true"),
	SHOW ("Show", "true"),
	COMMAND ("Command", "");