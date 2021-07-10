This plugin is designed for timed quests, e.g. "collect 15 wood in 5 minutes". When the quest plugin starts the quests (resp. the objective), it monitors the quest for two finalization situations:

1. The player has collected his 15 woord in time. Then the quest plugin can cancel the Bossbar and continues with normal quest progress
2. The Bossbar has reached its end value. Then the Bossbar notifys the quest plugin about the timeout. The questplugin cancels the quest and send the player back to start.

Key features of the BossbarCountdown Plugin are:

* Start a countdown
* Display the countdown progress as Bossbar
* Perform a predefined action when the countdown is finished
* Cancel the countdown if a superior logic decides that the countdown is no longer needed
