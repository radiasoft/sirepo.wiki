# Job Management

## Components and Communication

[sirepo.job_api](https://github.com/radiasoft/sirepo/blob/master/sirepo/job_api.py)
is the entry point into the job system for the GUI. This consists of HTTP requests
to the [supervisor](https://github.com/radiasoft/sirepo/blob/master/sirepo/job_supervisor.py),
which runs as
[a separate Tornado process](https://github.com/radiasoft/sirepo/blob/master/sirepo/pkcli/job_supervisor.py).

The supervisor sends
Ops ([search: `class _Op`](https://github.com/radiasoft/sirepo/blob/master/sirepo/job_supervisor.py))
via [drivers](https://github.com/radiasoft/sirepo/blob/master/sirepo/job_driver/__init__.py),
which will start
[a job_agent process](https://github.com/radiasoft/sirepo/blob/master/sirepo/pkcli/job_agent.py).

Ops are sent asynchronously over a single Websocket connection to each
job_agent.  An Op has at least one response, and sometimes multiple
responses (repeated status updates). This means that Ops are a "state"
to be managed.

Some API calls result in multiple Ops, but map one-to-one to an Op.

Due to legacy of how the GUI works, APIs are sent that have modal
responses, specifically runSimulation, which results either in a status
response or a result (for sequential executions only).

Ops can be queued or pending (already sent to job_agent). API replies
are always synchronous.

## API/Op State Transitions

[Issue #2164](https://github.com/radiasoft/sirepo/issues/2164) caused
us to step back and evaluate the state trnansitions. The following maps
state transitions due to API events when a job has a particular Op pending.

OP_ANALYSIS is a single entry point, which results in a subprocess
call to
[job_cmd](https://github.com/radiasoft/sirepo/blob/master/sirepo/pkcli/job_agent.py)
with an entry point for each jobCmd: cancel, compute,
get_simulation_frame, prepare_simulation, sbatch_status,
sequential_result. These will be referred to by name with the prefix `job_cmd.` to
imply OP_ANALYSIS. More confusing is that OP_RUN results in
job_cmd.compute and sometimes also a job_cmd.sbatch_status, but
for state transitions in the Supervisor, a pending OP_RUN is sufficient.

### API: downloadDataFile

### API: jobSupervisorPing

Special API: HTTP request to return state of supervisor synchronously,
independent of a particular job.

### API: runCancel

* OP_CANCEL
* OP_RUN
* job_cmd.get_data_file
* job_cmd.get_simulation_frame
* job_cmd.sequential_result

### API: runSimulation

|Pending Op|Action
|-|-|
|OP_CANCEL|[queue](#action-queue)|
|OP_RUN|status_or_force|
* job_cmd.get_data_file
* job_cmd.get_simulation_frame
* job_cmd.sequential_result

### API: runStatus

### API: sbatchLogin

### API: simulationFrame


### Action: queue

put the translated op in the queue for the job,
e.g. runCancel enqueues OP_CANCEL.

* status_or_force - If force, issue a cancel then run.  If the hash
matches the running job, reply status. Otherwise, if the hash doesn't
match, it's an error.
