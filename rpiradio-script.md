# rpiradio.bat DOS script

The script rpiradio.bat will

* transfer .mp3 files from a given directory on a Raspberry Pi,
* into a given folder on a Windows PC,
* delete those .mp3 files from the Raspberry Pi.
* The necessary paths must be entered in the SETUP SECTION near the beginning of the script.
* (Optionally) log activity to a log file.

The script uses PuTTY CLI utilities: pscp.exe and plink.exe.

* These programs are included in the standard [PuTTY download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* The script requires configuration of a paths, a user name and password, in the SETUP SECTION.
  * If preferred, set up a PuTTY profile for the Pi and alter SETUP variables and the pscp/plink commands to use that profile.

## Setup

Before running the script for the first time, enter local path and Pi informationin the SETUP SECTION. All of these paths must exist before the script is run.

Logging is option, but recommended. The script will automatically restrict log file length to `maxLogLines`.

## Running rpiradio.bat manually

The script can be run at any time to catch up with .mp3 files recorded recently.

No parmeters are required. So change to the directory containing the script, and simply run

`rpiradio.bat`

Or, use a full path, for example,

`c:\rhmc\tr\rpiradio.bat`

## Running the script from Task Scheduler

I find it convenient to run this script automatically every time my PC wakes up from sleep. This can be done in Windows Task Scheduler with a Custom Event Filter,

* Open Task Scheduler and click on “Create a Task” to create a new task.
* In the new panel which opens, fill the “General” with a name. I use "Waking up". 
  * Check "Run only when user is logged on"
* Next, switch to the “Triggers” tab and choose “New”. 
* Another Panel will open. At the top of this Panel, choose “On an event” from the drop-down menu.
  * Choose “Custom” under Settings
  * Click “New Event Filter”.
  * Create a “Custom Event Filter” with:
    * Event Level: Information
    * By Log, Event Logs: Windows Logs > System
    * Event Sources: Power-Troubleshooter
    * Event ID: 1

* Now switch to the Actions tab and enter the program with a full path. For example: `c:\rhmc\tr\rpiradio.bat`
* In Conditions tab, uncheck the option labeled “Start the task only if the computer is on AC power”.
* Finally, save the task by clicking on OK.

Now, whenever your computer resumes from sleep or hibernate, rpiradio.bat will transfer files.
