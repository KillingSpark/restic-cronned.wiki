# Jobs #
A Job is one restic action like backup or forget. It can be triggered periodically by itself or it can be triggered by another Job.  
A Job can for example backup a folder and then trigger a forget on the same repo. With this approach no lock races should occur. If multiple Jobs try to work on the same Repo simultaniously one of them will fail. The failed job will be restarted after the retry period.

## Failure prevention/handling ##
Retries are meant to resolve the kind of failure where unpredictable conditions apply and a job must be started at a later point (but sooner than the next regular time). If a Job failes to execute it will be scheduled to be rerun at the next time that matches the "retryTimer" property of the Job, for a maximum of "maxFailedRetries".

Preconditions are meant to prohibit failure by predictable contiditons that prevent a backup from succeeding. They include checking for pathes to exist and servers to be routable/connectable. If you have more ideas for these kinds of preconditions please open an issue, I would gladly look into implementing these. (For example, I am looking into detecting udev devices before starting a backup). Preconditions are checked every "CheckPrecondsEvery" at most "CheckPrecondsMaxTimes" before the Job is seen as failed. If the Job failes the above Retry mechanism is used before the Job fails completely.

## Job Definition ##
Jobs are defined in json files with this structure (see JobJsons/ExampleBackup.json for a filled out example):  
These files need to be in a directory, that is specified by the first command line parameter
```
{
    "regularTimer":     string          //cron style definition of a time (non standard, the first entry is seconds not minutes)
    "retryTimer":       string          //cron style definition of a time (non standard, the first entry is seconds not minutes)          
    "maxFailedRetries": int,            //maximum retries before the job is killed entirely. Can be set to x < 0 for infinitly many  
    "JobName":          string,         //Identifies the Job. Recommended to be the same as the filename
    "NextJob"           string,         //Identifies the Job that should be triggered after this one
    "Username":         string,         //Username that was used to put the restic-repo password into the keyring
    "Service":          string,         //Service that was used to put the restic-repo password into the keyring
    "ResticPath":       string,          //Optional path to the executable of restic (maybe different versions for different repos, not in PATH...)
    "ResticArguments":  [string],        //all arguments for restic

    "CheckPrecondsEvery": int,           //If the check fails, retry x seconds later again
    "CheckPrecondsMaxTimes": int         //After y attempts the preconditions on this job are assumed to not be met any time in this period
    "Preconditions":
    {
        "PathesMust": [string],          //Pathes that must be present and not empty for the job to run (e.g. the mount point of an nfs)
        "HostsMustRoute": [string],      //Hosts that must be routable for the job to run (e.g. the host of an nfs or a sftp server)
        "HostsMustConnect":              //Hosts that must be connectable with tcp on the specified port
        [
            {"Host": string, "Port": int}
        ],
    },   
}
```