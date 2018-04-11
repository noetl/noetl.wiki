1. The configuration file must have a root key "ACTIONS".
2. "ACTIONS" may mean a "workflow" (job) or a "branch". 
3. Each sub "branch" or sub "workflow" should be stored in the separate file. As an analogy we can refer to Java classes where each class have to be defined in the single separate file.
4. Any variables might be defined in the root level of the configuration file, any properties can be specified at the actual "ACTION"'s level.


* N.B.  comments might be specified as  symbol "#" or "//". 
  [HACON](https://github.com/lightbend/config/blob/master/HOCON.md) notation is used for the example below.
  [Typesafe Config](https://lightbend.github.io/config/) Configuration library for JVM languages is used to handle the files.

  We may develop some kind of lightweght Document Oriented Database to store configuration files. Some example of python implementation of lightweight DB [TinyDB](http://tinydb.readthedocs.io/en/latest/intro.html), [gtihub repo for TinyDB](https://github.com/msiemens/tinydb). Otherwise we may keep configs just in the local folders.



Config example:  `/tmp/workflow1/job1.cfg`

```
# Internal parameters to identify workflow and inheritance, if exist. 
# JOB.ID should be unique across all workflows.

JOB.ID = "workflow1"
JOB.CFG.DIR = "/tmp/"${JOB.ID}      // path th the configuration folder if there is no database defined
JOB.CFG.STG = ${JOB.CFG.DIR}"/stg"  // staging folder for configuration file
JOB.CFG.FILE = "job1.cfg" 
JOB.CFG.MASTER.ID = ""              // if  JOB.CFG.MASTER.ID is empty of even not defined, that means this is a root/main JOB. like a Java main method to start the program. Let's call it a "driver" job.  

# Environemt variables
ENV.OS.HOST = "localhost"
ENV.OS.TEMP.DIR = "/tmp"
ENV.PROJECT.ROOT.DIR = "~/projects/noetl" 

# Project related variables
PROJECT.MAME = "noetl"
PROJECT.HOME.DIR = ${ENV.PROJECT.ROOT.DIR}

# Logging parameters
LOGGING.NAME = ${PROJECT.MAME} 
LOGGING.FILE.NAME = ${LOGGING.NAME}
LOGGING.FILE.NAME.EXTENTION = "log"
LOGGING.FILE.NAME.PATTERN = "datetime"
LOGGING.FILE.DIR = ${ENV.OS.TEMP.DIR}


# List of actions
# There is a "ACTION" name after "ACTIONS" keyword.
# The first "ACTION" is named "start" by naming convention, to define a starting point of an order of ACTIONS to be executed in pasticular workflow.   
ACTIONS.start.DESCRIPTION = "start: processing for ${PROJECT.NAME} is started"  
ACTIONS.start.NEXT.SUCCESS = ["task1"]                      // the brackets mean that list of next ACTIONS to be forked should be listed. If one action is specified, the only one action will be executed without any fork.
ACTIONS.start.NEXT.FAILURE = ["exit"]                       // the link to the ACTION that have to be executed in case of failure. "terminate" will be used to stop all nested workflows as well.
```

example of config file called at starting of JOB.ID = "workflow1":  `/tmp/workflow1/task1.cfg`

* N.B. All root variables will be inherit from the ancestor (MASTER) workflow. No need to specify it again.

# option 1:

```
JOB.ID = "task1"
JOB.CFG.DIR = "/tmp/"${JOB.ID}      
JOB.CFG.STG = ${JOB.CFG.DIR}"/stg" 
JOB.CFG.FILE = "task1.cfg" 
JOB.CFG.MASTER.ID = "workflow1" 

ACTIONS.start.DESCRIPTION = "Create and remove a file in the temp directory"  
ACTIONS.start.NEXT.SUCCESS = ["step1"]                      // 
ACTIONS.start.NEXT.FAILURE = ["exit"]                       // 

ACTIONS.step1.DESCRIPTION = "Create a list of files in the temp folder"  
ACTIONS.step1.NEXT.SUCCESS = ["step2"]                      // 
ACTIONS.step1.NEXT.FAILURE = ["exit"]                       // 
ACTIONS.step1.CALL.FUNC = "shell"                           // defines what execution wrapper have to be used. E.g. shell, rest, db.
ACTIONS.step1.CALL.TYPE = "ASYNC"                           // defines if the call should be asyncronous or syncronous - "SYNC" or "ASYNC"
ACTIONS.step1.CALL.REPEAT.RANGE.FROM = 1                    // "REPEAT" mean that ACTION have to be repited in parallel or sequantually by applying values from the specified range. 
ACTIONS.step1.CALL.REPEAT.RANGE.TO = 10                     // 
ACTIONS.step1.CALL.REPEAT.RANGE.INCREMENT = 1               // "INCREMENT" defines range step.
ACTIONS.step1.CALL.REPEAT.RANGE.DATATYPE = "integer"        // "DATATYPE" is a datatype for range values.
ACTIONS.step1.CALL.EXEC.URL = ["localhost"]
ACTIONS.step1.CALL.EXEC.CMD = [["ls -ltr ${WORKFLOW.STAGING}"], ["echo '${PROJECT.NAME}'"]]


ACTIONS.step2.DESCRIPTION = "Create and write to file for each REPEAT value"  
ACTIONS.step2.NEXT.SUCCESS = ["step3"]                      // 
ACTIONS.step2.NEXT.FAILURE = ["exit"]                       // 
ACTIONS.step2.CALL.FUNC = "shell"                           // defines what execution wrapper have to be used. E.g. shell, rest, db.
ACTIONS.step2.CALL.TYPE = "SYNC"                           // defines if the call should be asyncronous or syncronous - "SYNC" or "ASYNC"
ACTIONS.step2.CALL.REPEAT.RANGE.FROM = "2011-09-01"         // "REPEAT" mean that ACTION have to be repited in parallel or sequantually by applying values from the specified range. 
ACTIONS.step2.CALL.REPEAT.RANGE.TO = "2011-12-01"         
ACTIONS.step2.CALL.REPEAT.RANGE.INCREMENT = "1M"            // One month
ACTIONS.step2.CALL.REPEAT.RANGE.DATATYPE = "date"       
ACTIONS.step2.CALL.REPEAT.RANGE.FORMAT = "%Y-%m-%d"         // Year - Month - Day
ACTIONS.step2.CALL.EXEC.CMD = [["echo \"Cursor [%Y%m]\" > ${ENV.PROJECT.ROOT.DIR}/[%Y%m].test"]]
```

[Overview](https://photos.app.goo.gl/MX9tPo2JMt0eFuwB3)

https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html

# option 2:

```
OS.UNIX.HOME="/tmp" //  variable to be use for workflow

action.db.host = "localhost"   // database host name
action.db.home = ${OS.UNIX.HOME} // location for the root folder of config files
action.id = job1 // unique id for the level where the config is specified. Should be the same as a config file name.
action.db.file = ${action.id}".cfg" // the config file name
action.db.path = ${action.db.home}  // Directory path for current config file. "action.db.home" is for upper level of configuration, otherwise parrent level for nested configs files should be specified. Option 2 - we can leave it empty for the root configs.
action.db.root = "rootworkflow1". 
action.run.main = ["job1"]  // entry point for the current workflow, specifies one or more actions to be started from. 


actions.job1.description = "workflow to manage files"
actions.job1.type = "workflow"
actions.job1.run.when = true
actions.job1.run.exit.code = 0
actions.job1.run.state = "succeeded"
actions.job1.run.next = ["step1","step2"]

actions.step1.description = "create file"
actions.step1.type = "step"
actions.step1.run.after.actions.job1.run.exit.code = 0
actions.step1.run.after.actions.job1.run.state = "succeeded"
actions.step1.run.url = ["localhost"]
actions.step1.run.fun.name = "execShell"
actions.step1.run.fun.args = ["ls -ltr"]
actions.step1.run.state = "pending"
actions.step1.run.exit.code = 0
actions.step1.run.message = "waitning for start"
actions.step1.run.next = ["step3"]
```

# option 3

test task:

1. action 1 - add record to file, if file does not exists in the specified directory, create a new file. If directory doesn't exists, create a new folder. 
2. action 2 - move all files in the given folder that have been created before yesterday to archived folder.
3. action 3 - delete all files in the staging folder that have been archived.

```
OS.UNIX.HOME="/tmp"
OS.UNIX.JOB1.RUN=true
action.db.name = "job1db"
action.db.host = "localhost"
action.db.home = ${OS.UNIX.HOME}
action.db.path = ${action.db.home}
action.db.file = "job1.cfg"
action.id = job1

actions.job1.description = "workflow to manage files"
actions.job1.type = "workflow"
actions.job1.run.when = "OS.UNIX.JOB1.RUN = true"
actions.job1.run.url.hosts = ["localhost"]
actions.job1.run.fun.name = "workflow"
actions.job1.run.fun.args = ["start"]
actions.job1.run.state = "pending"
actions.job1.run.exit.code = 0
actions.job1.run.message = "waitning for start"
actions.job1.run.next = ["step1","step2"]

actions.step1.description = "create file"
actions.step1.type = "step"
actions.step1.run.after = ["job1"]
actions.step1.run.url = ["localhost"]
actions.step1.run.fun.name = "run-shell"
actions.step1.run.fun.args = ["ls -ltr"]
actions.step1.run.state = "pending"
actions.step1.run.exit.code = 0
actions.step1.run.message = "waitning for start"
actions.step1.run.next = ["step3"]
```