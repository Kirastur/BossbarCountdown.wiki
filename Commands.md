## /bbcd start _Template_ _Player_
Start a Bossbar with the given template for the given player. If the Bossbar does not exists, it will be created with the start-values and beginns countdown. If the Bossbar does already exists for this player, it will end the pause and continue with countdown.

## /bbcd stop _Template_ _Player_ 
Stop a running Bosbar, so it will not countdown any longer. The Bossbar itself is not deleted and the visible status is not changed, only the progress is paused. An error message is displayed if the Bossbar does not exists for the given player.

## /bbcd show _Template_ _Player_ 
Display a Bossbar with the given template for the given player. If the Bossbar does not exists, it will be created with the start-values (and if _autostart_ is set to _true_ it will start the countdown). If the Bossbar does already exists for this player, it will only change the visible status to true.

## /bbcd hide _Template_ _Player_ 
Hide the Bossbar for the given player, so it is no longer visible. If the countdown is active, it will continue contdown and fire the event when the goal is reached.

## /bbcd cancel _Template_ _Player_
Remove the Bossbar from the given player. The Bossbar gets invisible, the countdown is stopped and all values (like the current progress) are removed. No event is fired and no command is executed.
Annotation:  When the countdown reachs is's goal, the Bossbar is automatically removed, so you do not need an extra cencel.





HELP ("help", false, false, false, false),
	SHOW ("show", true, true, false, false),
	HIDE ("hide", true, true, false, false),
	SETPROGRESS ("setprogress", true, true, true, false),
	SETSPEED ("setspeed", true, true, true, false),
	SETTITLE ("settitle", true, true, true, true),
	CANCEL ("cancel", true, true, false, false),
	LIST ("list", false, false, false, false),
	INFO ("info", false, false, false, false),
	RELOAD ("reload", fals