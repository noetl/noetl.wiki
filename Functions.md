Function			| Description|
--------			|-------------|
[addTime](https://github.com/akuksin/noetl/wiki/addTime) | Returns instances of all dates between two dates given a timedelta|
[curPattern](https://github.com/akuksin/noetl/wiki/curPattern) | Finds all instances of a patter, stores them in a list, and iterates through the indices of the list. |
[doTest](https://github.com/akuksin/noetl/wiki/doTest) | Executes the testList from the WORKFLOW.TEST.FUNCTIONS in the config file|
[forkBranches](https://github.com/akuksin/noetl/wiki/forkBranches) |Iterates through the branchQueue, and on each iteration  creates a Thread instance with a target function queue and arguments task and branchQueue that will be passed into runBranchQueue for each branch|
[getConfig](https://github.com/akuksin/noetl/wiki/getConfig) | Returns cfg, corresponding to the confRequest|
[getCursor](https://github.com/akuksin/noetl/wiki/getCursor) | Iterates through each element in cursor|
[getStep](https://github.com/akuksin/noetl/wiki/getStep) |Retrieves the current step instance by accessing the branch's curStep in the list of the branch's steps |
[getTask](https://github.com/akuksin/noetl/wiki/getTask) | |
[getWaittime](https://github.com/akuksin/noetl/wiki/getWaittime) |Returns the waittime in seconds|
[initiateLog](https://github.com/akuksin/noetl/wiki/initiateLog) |Gets the Log Directory path from the configuration, and if e directory does not already exist, it is created|
[initiateRep](https://github.com/akuksin/noetl/wiki/initiateRep) |Opens the report file and writes the batchDateTime to it |
[main](https://github.com/akuksin/noetl/wiki/main) |Opens and loads the configuration file, specified by the ConfigFileName, parses it, and stores it in a variable|
[makeBranches](https://github.com/akuksin/noetl/wiki/makeBranches) |Sets up the join steps and branches|
[runBranchQueue](https://github.com/akuksin/noetl/wiki/runBranchQueue)|Gets the next branch from the branchQueue|
[runQueue](https://github.com/akuksin/noetl/wiki/runQueue) |Gets the next job from the cursorQueue |
[runShell](https://github.com/akuksin/noetl/wiki/runShell) |Loops through the execLists, which is a list of the step's command steps |
[runStep](https://github.com/akuksin/noetl/wiki/runStep) |The cursorQueue is instantiated|
[runTask](https://github.com/akuksin/noetl/wiki/runTask) |Iterates through each of the values in the start dictionary, and puts the branch in the branchQueue|
[runThreads](https://github.com/akuksin/noetl/wiki/runThreads) |Runs a certain number of cursors, determined by the number of threads (the size of the cursorQueue), in parallel|
[sendMail](https://github.com/akuksin/noetl/wiki/sendMail) |Executes the mail command, which sends a notification via mail, and writes information to the log file|