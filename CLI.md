### BTU Command Line Interface (CLI)

Type **`btu`** in your terminal to run the Command Line Interface (CLI).\
You should see results like the following:

```
btu-cli 0.1.0
Brian Pond <brian@datahenge.com>
CLI for BTU Scheduler

USAGE:
    btu [FLAGS] <SUBCOMMAND>

FLAGS:
    -d               turn on debugging information
    -h, --help       Prints help information
    -V, --version    Prints version information

SUBCOMMANDS:
    ...
    ...
    ...
```

### Available Commands

##### `bytes-webserver`

* Usage: `btu bytes-webserver`
* Purpose: This command is useful for *testing.*  It calls the Frappe web server's 'bytes_from_caller' RPC function, and returns results.

##### `list-jobs`
* Usage: `btu list-jobs`
* Purpose: List all known `Jobs` in the Redis Queue (RQ).  RQ defines a Job as _"A job is a Python object, representing a function that is invoked asynchronously in a worker (background) process."_  The official documentation can be found [here](https://python-rq.org/docs/jobs/)

##### `list-tasks`
* Usage: `btu list-jobs`
* Purpose: List all Submitted Tasks stored in the Frappe MariaDB database.  This is helpful when you want to know what BTU Tasks exist in the ERP, without logging into the web application

##### `ping-webserver`
* Usage: `btu ping-webserver`
* Purpose: This command is useful for *testing.*  It calls the Frappe web server's 'ping_from_caller' RPC function, and returns results.

##### `print-config`
* Usage: `btu print-config`
* Purpose: Shows the contents of the BTU configuration file in the terminal.  The TOML configuration file is located here: `etc/btu_scheduler/btu_scheduler.toml`

##### `queue-job-now`
* Usage: `btu queue-job-now <rq_job_id>`
* Purpose: Given an existing RQ Job, enqueue that job immediately in RQ.  The job will be run by the next available Worker.  You might use this function for testing that BTU is working.  Or whenever you need some Python code to execute immediately in RQ.

##### `queue-task-now`
* Usage: `btu queue-task-now <btu_task_id>`
* Purpose:  Given an existing BTU Task, create the equivalent RQ Job, and enqueue that job immediately in RQ.  Similar to `queue-job-now` above, except you don't need a pre-existing RQ Job.  Instead, this command reads from `tabBTU Task`, creates an RQ Job for you, and then places it in a queue.

##### `show-scheduled`
* Usage: `btu show-scheduled`
* Purpose: Show RQ Jobs that are scheduled for future execution.

##### `show-job`
* Usage: `btu show-job`
* Purpose: Show all information about a specific RQ Job.