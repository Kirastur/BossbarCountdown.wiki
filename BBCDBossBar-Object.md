This is the object which handles a runtime Bossbar attached to a player.

**Attention:** Don't use the creator. Use `BBCDBossBar.addBbcdBossBar` instead.
	
## getName()
    public String getName()
Get the Name of the template used for this Bossbar.

## getPlayer
    public Player getPlayer()
Get the playe rthe Bossbar is attached to.

## public double getProgress
    public double getProgress()
Get the current progress.

## setProgress
    public void setProgress(double progress) throws BBCDException
Set the current progress. This can also be done if the Countdown is currently running. An exception is thrown if you try to set a new progres while the Coundtown has already finished.

## setInitialProgress
    public void setInitialProgress() throws BBCDException
Set the current progress back to its initial value. An exception is thrown if you try to set a new progres while the Coundtown has already finished.

## getSpeed()
    public double getSpeed()
Get the current countdown-speed.

## setSpeed
    public void setSpeed(double speed)
Set a new countdown-speed.

## getTitle
    public String getTitle()
Get the current title.

## setTitle
    public void setTitle(String title)
Set a new title for the Bossbar.

## public boolean isRunning
    public boolean isRunning()
Return _true_ if the countdown is currently running, or _false_ if the countdown is paused or the goal was already reached.


public boolean isFinished() {
public void start() throws BBCDException {
public void stop() {
public void finish() {
public BBCDTemplate getBbcdTemplate() {
public boolean isVisible() {
public void setVisible(boolean newVisible) {
	public void handleTick() throws BBCDException {
