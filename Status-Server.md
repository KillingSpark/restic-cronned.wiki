# Status-Server #
Restic-Cronned is able to start an Http-Server on a given port. This server exposes the current status of the Job-Queue and enables the user to issue commands to the server. The server is only started if a port is given. I am currently considering implementing this server over unix-sockets as an alternative for better security on devices like laptops.

You can use the rccommand tool to do these for you if you dont want to use curl

* rc-commands COMMAND JOBNAME Translates into /COMMAND?name=JOBNAME. If no name is needed it is ignored if given.


## Commands ##
* `/trigger?name=JOBNAME`
* `/stop?name=JOBNAME`
* `/stopall`
* `/restart?name=JOBNAME`
* `/reload?name=JOBNAME` <-- requires the file to be named `JOBNAME.json`