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
Define sthe value of the left border of the bossbar. The classic bosbar has a range from 0.0 to 1.0. Bit the BossbarContrown you can define 

	RIGHT ("Right", "1.0"),
	START ("Start", "1.0"),
	SPEED ("Speed", "-0.01"),
	END ("End", "0.0"),
	AUTOSTART ("Autostart", "true"),
	SHOW ("Show", "true"),
	COMMAND ("Command", "");