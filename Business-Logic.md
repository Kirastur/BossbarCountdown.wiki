This plugin is designed for timed quests, e.g. "collect 15 wood in 5 minutes" and works in conjunction with different quest plugins. When the quest plugin starts the quests (resp. the objective), it monitors the quest for two finalization situations (events):

1. The player has collected his 15 woord in time. Then the quest plugin can cancel the Bossbar and continues with normal quest progress
2. The Bossbar has reached its end value. Then the Bossbar notifys the quest plugin about the timeout. The questplugin cancels the quest and send the player back to start.

Key features of the BossbarCountdown plugin are:

* Start a countdown
* Display the countdown progress as Bossbar
* Perform a predefined action when the countdown is finished
* Cancel the countdown if a superior logic decides that the countdown is no longer needed

If the agents logs out during countdown, the Bossbar gets deleted without any notification.

The Bossbars are organzied in _Templates_. A Template defines:

* The layout of the Bossbar (color, title etc.)
* The start-value, end-value and countdown-speed
* The action which should be performed when the goal (end-value) is reached

In contrast to the "classic" minecraft bossbar, where a bossbar can be assigned to multiple players, a BossbarCountdown can only assigned to a single player. Of cause you can assign the same template to different players, but each player will have its individual contdown progress.

At the same time, the same template can be assigent to the same player only once, so the combination of TemplateName and PlayerName is unique. 
