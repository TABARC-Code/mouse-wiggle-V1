## `IDIOTS_GUIDE.md`

```markdown
# The Idiot’s Guide to mouse-wiggle

This guide assumes:
- You want the screen to stay awake
- You do not want to become a Windows intern
- You are tired

## Step 1: Download the file

Get `mouse-wiggle.ps1`.

Put it somewhere obvious.
Example:
- Desktop
- Downloads
- A folder called “things that stop Windows being annoying”

## Step 2: Run it

Right-click the file.

Click:
- Run with PowerShell

A blue window appears.
That is good.
That means it’s working.

## Step 3: If Windows throws a tantrum

If you see a message about scripts being blocked:

Open PowerShell and run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
Then run the script again.

This does NOT:

break security

grant admin powers

persist after the window closes

It just tells PowerShell to calm down for five minutes.

Step 4: Leave it alone
As long as the PowerShell window stays open:

the mouse will wiggle

the screen will stay awake

You can minimise the window.
Do not close it unless you want the script to stop.

Step 5: Stop it
When you are done:

close the PowerShell window

or press Ctrl+C inside it

That’s it.
Nothing is left behind.
Nothing is installed.
Nothing is scheduled.

Common mistakes
“I closed the window and it stopped”
Yes. That is how programs work.

“Can I make it start automatically?”
Yes, but that’s a different repo and a different problem.

“Is this dangerous?”
No. It moves the mouse by one pixel.
If this is dangerous, Windows already lost the war.

Final note
This script is intentionally dumb.
Dumb scripts fail less.
