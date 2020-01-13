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

The tables below have links to actions which are define further down.

### API: downloadDataFile

|Pending Op|Action|
|-|-|
|OP_CANCEL||
|OP_RUN||
|job_cmd.get_data_file||
|job_cmd.get_simulation_frame||
|job_cmd.sequential_result||

### API: jobSupervisorPing

Special API: HTTP request to return state of supervisor synchronously,
independent of a particular job.

### API: runCancel

|Pending Op|Action|
|-|-|
|OP_CANCEL|[reply_canceled](#action-reply_canceled)|
|OP_RUN|[cancel](#action-cancel)|
|job_cmd.get_data_file|[reply_normally](#action-reply_normally)|
|job_cmd.get_simulation_frame|[reply_normally](#action-reply_normally)|
|job_cmd.sequential_result|[discard_and_cancel](#action-discard_and_cancel)|

### API: runSimulation

|Pending Op|Action|
|-|-|
|None||
|OP_CANCEL|[queue](#action-queue)|
|OP_RUN|[status_or_force](#action-status_or_force)|
|job_cmd.get_data_file|[queue_or_reply](#action-queue_or_reply)|
|job_cmd.get_simulation_frame|[queue_or_reply](#action-queue_or_reply)|
|job_cmd.sequential_result|[queue_or_reply](#action-queue_or_reply)|

### API: runStatus

|Pending Op|Action|
|-|-|
|None|[status_or_result](#status_or_result)|
|OP_CANCEL|[status](#action-status)|
|OP_RUN|[status](#action-status)|
|job_cmd.get_data_file||
|job_cmd.get_simulation_frame||
|job_cmd.sequential_result||

### API: sbatchLogin

*Not currently being handled in this state transition diagram.*

All other APIs should be queued until the sbatchLogin completes.

### API: simulationFrame

|Pending Op|Action|
|-|-|
|OP_CANCEL||
|OP_RUN||
|job_cmd.get_data_file||
|job_cmd.get_simulation_frame||
|job_cmd.sequential_result||

### Action: cancel

If the computeJobHash and computeJobSerial are valid, set the state to
canceled. Send a OP_CANCEL to the agent. Wait for the reply.

### Action: discard_and_cancel

Wait for a reply, discard it, and reply canceled.

### Action: queue

Put the translated op in the driver's queue (ops_pending_send).
e.g. runCancel enqueues OP_CANCEL.

### Action: queue_or_reply

If the request has a valid hash and computeJobSerial, queue the Op.

Otherwise, reply not found or hash collision.

Put the translated op in the driver's queue (ops_pending_send).
e.g. runCancel enqueues OP_CANCEL.

### Action: reply_canceled

Reply canceled (even if the hash/serial is invalid).

### Action: reply_normally

Wait for the pending Op to complete and return the reply as received
(no need to check hash).

### Action: status

If the computeJobSerial and computeJobHash are valid, reply
immediately with the status of the ComputeJob.

Otherwise, reply `missing`.

### Action: status_or_force

If force, send a cancel, wait
for cancel to complete, then send run (ahead of any other
ops_pending_send).
*rjn: rethinking this. The force should meand that GUI issues a cancel
first, then a run. We need to avoid this type of state management
in the supervisor, because the GUI should know the state of the simulation
at all times. If the state disagrees, it's because another GUI is doing
something simultaneously, and that should result in an error.*

If the hash matches the running job, reply status.

Otherwise, if the hash doesn't match, it's an error (the
GUI should have canceled before trying to start, or there is a
collision with another simulation).

### Action: status_or_result

If the computeJobSerial and computeJobHash are valid,
reply status for parallel jobs, else send `job_cmd.sequential_result` and
reply with value received.

Otherwise, reply `missing`.
