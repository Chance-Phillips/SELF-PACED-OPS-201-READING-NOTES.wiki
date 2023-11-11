The built in ability to revert to a working setup for an OS could be extremely useful in any aspect of the IT world. For instance, if you were installing new/updated drivers for a peripheral device and chose the wrong settings or worse the wrong drive, being able to start over fresh in a matter of minutes could save hours/days of trying to find the mistake. In the cybersecurity realm, it would allow a person to revert back any changed to software, registry, or drivers made by attackers, allowing for a quicker resolution to the threat. 

1. What is the purpose of the Windows System Restore tool?
    * The Windows System Restore tool allows you to "restore" a windows system to the last point designated as a clear restore point. This reversion covers the software, registry, and drive configuration.
1. How long does it usually take to use the System Restore tool in Windows?
    * This process typically takes 10-30 minutes for most issues.
1. How do you start a System Restore from the command prompt?
    * From the command prompt, the command "rstrui.exe" will open the Windows System Restore wizard. 
1. What options are available if System Restore did not fix the problem?
    * There are two options if the issue still exists after System Restore is completed. The first option would be to simply select an older restore point from which to launch another attempt with the System Restore tool, assuming there is an older option available. Outside of that you would have to move on and continue troubleshooting.

## Things I want to know more about
1. How to create new "restore points"
1. Why this tool doesn't affect your files inside Windows. If it reverts to an older version of everything else, how does it avoid files created after the restore point?