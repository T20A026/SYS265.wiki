This weeks lab was on the creation of AD OU's, and group policy changes to commit software changes to certain computers and users associated with them. 

Most of the functions that we preformed in this lab where accessible via a GUI but some notable powershell commands for automation,or ease of administration are:
Creating a new OU: New-ADOrganizationalUnit -Name "_OU NAME HERE_"
Finding an objects "identity": DSQuery _OBJECT TYPE_ -name "_OBJECT NAME_"
Removing an OU: Remove-ADOrganizationalUnit -identity "_OU IDENTIY HERE_"
Moving an Object to an OU: Move-ADobject -Identity "_OBJECT YOU WANT TO MOVE_" -TargetPath "_TARGET OU_"
Searching an event by ID: Get-WinEvent -FilterHashtabel @{logname='_LOG GENERAL TYPE_'; id=_LOG ID_} -MaxEvents 1

Overall you can tell that the GUI is designed for this type of administration, but power-shell commands are an invaluable tool for a more experienced user, and for remotely managing systems using SSH, or a system with no GUI, or associated management server. 