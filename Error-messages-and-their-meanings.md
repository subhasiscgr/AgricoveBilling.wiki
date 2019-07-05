### Database Corrupted:

Possible Issue: The database file has been edited by some other program and is now in inconsistent state. 

Solution: Delete the database file and restart the application.

### Installation Corrupted:

Possible Issue: The printform.rpt file is missing.
Solution: Reinstall the program.

### Database write permission not available

Possible Issue: The installation directory is read-only
Solution: Manually edit the folder permission that the database file is in.

### Value out of bounds

Possible Issue: The program doesn't support amounts that large
Solution: Check your input values

### CrystalReports not installed

Possible Issue: You uninstalled CrystalReports runtime
Solution: You need to keep CrystalReports 32bit runtime installed to keep the print functionality. The installed comes with AgricoveBilling installer. Run it again.