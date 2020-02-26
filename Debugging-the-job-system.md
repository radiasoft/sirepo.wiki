# Debugging the job system
Debugging the job system involves looking at logs for the Flask server, job
supervisor, and agent(s). Agents in the local, Docker, and Sbatch execution
modes all write their logs messages to different locations but interpretation of
the logs is generally the same. Below you'll find instructions for debugging the
job system independent of the type of agents running and below that you'll find
specific instructions for the different types of agents.

## General debugging of the job system
Regardless of the type of agent in use, the Flask server and the job supervisor
are debugged in the same manner. The keys you'll use to track the flow of
messages across the system are the same. These id's identify a compute job
(computeJid), a user (uid), a location where a simulation is run (runDir), an
operation (opIds), and an agent (agentId).

Across the system we try to use the pkdebug_str() (ex [for a
ServerReq](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L119))
method to format the string representation of objects. This method is similar to
\_\_str\_\_ except [it passes
through](https://github.com/radiasoft/pykern/blob/7f53a2d8647699dcf6384f1627d5c6a57e999ddc/pykern/pkdebug.py#L624)
our truncation and redaction logging system.

### Important Id's
#### uid (user id)
Every user has a globally unique 8 character id (ex `vn9m3eZW`).

#### computeJid (compute job id)
Each simulation corresponds to a globally unique computeJid . The supervisor
[keeps a
record](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L181)
of every computeJid and uses them as the first level of separation for
requests. [Compute jid's are composed
of](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/sim_data/__init__.py#L395)
a user id, simulation id, and compute model each separated by a dash (ex
`vn9m3eZW-i9btqxdR-fluxReport`).

#### agentId
AgentId's uniquely identify an instance of an agent. They are [assigned to each
agent](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L51)
for the life of the job supervisor. Even if an agent is killed (or crashes) and
is restarted it will still have the same agentId. Every incoming message will
have an agentId letting the supervisor know which agent the message is from.

AgentId's are a **secret**. They uniquely identify an agent and are used to route
incoming messages. If they were to be exposed anyone with the id could
impersonate that agent.

Agents Ids are [32 character randomly generated
strings](https://github.com/radiasoft/sirepo/blob/a8b9730077974b45e0ea985a76eb424a7c541ea5/sirepo/util.py#L197)
(ex `VrwfCGHEGFf9mHdIEwYKsTmVy1XSBqI3`) but in log messages we truncate the id
to be [only the first four
characters](https://github.com/radiasoft/sirepo/blob/a8b9730077974b45e0ea985a76eb424a7c541ea5/sirepo/job_driver/__init__.py#L199)
(ex `VrwfCGHEGFf9mHdIEwYKsTmVy1XSBqI3` becomes `Vrwf`) which is enough for
identification in logs.

#### opId (operation id)
OpId's uniquely identify [an instance of an
op](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L613). The
opId's are the primary key used to identify messages between the supervisor and
the agent. An opId is an "operation" (ex run a simulation) which may result in
one or more messages (ex the simulation is started and in a subsequent message
here is the status of it). Regardless of how many messages they will all have
the same opId.

OpId's are similar to agentId's in that they are 32 character uuids that are
truncated to 6 characters in the logs.

#### runDir (run directory)
Run dir's are filesystem locations in the db where a simulation is run. In the
docker and local case the runDirs are on the host the simulation is run on. In
the sbatch case they are on the sbatch host. You can eaxamine the runDir to see
the files that have been used in the simulation (ex in.json, parameters.py). A
runDir has a few components that can be useful to pull information out of.

For example imagine this runDir
`/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW/srw/i9btqxdR/multiElectronAnimation`. You
will find the user id (`.../user/<user-id>`; vn9m3eZW in the example), the
simulation type (`.../<user-id>/<simulation-type>`; srw in the example),
simulation Id (`.../<simulation-type>/<simulation-id>`; i9btqxdR in the
example), and compute model (`.../<simulation-id>/<compute-model>`;
multiElectronAnimation in the example). With these keys you can find other
pieces of information about the job (ex computeJid).

## The Flask server
The Flask server is usually the least interesting/buggy place to look when
debugging the job system. The bulk of its work is to translate request to
properly formatted messages for the job supervisor. It is the place where some
keys that will be used throughout the system (ex computeJid and uid) are [put on
the
request](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py#L194).

In the logs you will see messages like:

```text
Feb 24 15:50:33  3412   126 ../sirepo/job_api.py:182:_request api=api_simulationFrame runDir=/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW/srw/i9btqxdR/multiElectronAnimation
```

These tell you what api was requested (ex `api_simulationFrame`) and the runDir
(ex
`/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW/srw/i9btqxdR/multiElectronAnimation`)
in use.

## The job supervisor
The job supervisor is the broker of all messages in the system. It is likely the
most important place to read logs when debugging the job system.

### Supervisor db files
For each simulation the supervisor uses the computeJid (compute job id) as the
"primary key" to [keep track of the
simulation](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L181).

The supervisor keeps a record of every computeJid and
[metadata](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L262)
about the it (ex start time, status). It [persists this
data](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L292)
to the database in json files. The filename for each file is the computeJid. The
files also contain a list of historic runs of the computeJid with a few of the
most important [metadata
fields](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L39).

The files are persisted in
[`<srdb-root>/supervisor-job/<compute-jid>.json`](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L77).

These files are most useful when you want to know what information the
supervisor has about a computeJid (ex the status of the simulation).

### Supervisor log messages.
The supervisor log messages are crucial in debugging the system. In development
they are written to stdout and on production they are written to journald.

In the journald case you can read the logs using `journalctl -u
sirepo_job_supervisor`. This is configured using
[rsconf](https://github.com/radiasoft/rsconf/blob/2a3a0d895d72a9b4579747e7eccad4fc09d51019/rsconf/component/sirepo_job_supervisor.py#L30%C2%A0which)

## Agents
Each agent writes their logs to different locations.

### Local
Local agents write their logs to the same stdout stream as the supervisor. This
makes local development easier so you can see sequential logs between the
supervisor and agent interleaved correctly.

### Docker
Docker agents write their logs to journald in development and production. In
order to find the logs you need two pieces of information. First, you need the
container name. This is in the form `srj-<s || p>-<user-id>` (s stands for
sequential and p for parallel). Second, you need the host that the docker agent
is running on. In development this is always your local machine so the host
isn't important but in production we run the agents on multiple machines. You
need to ssh into the specific host to get the logs. To find the host in the
supervisor logs search for the uid and the keyword "running" and "run" (ex
`vn9m3eZW.*running.* run `). This will yield a log line like:</br>
``` text
Feb 24 20:07:49  9207     0 sirepo/job_driver/docker.py:183:_cmd self=DockerDriver(agentId=3gr1Uu kind=sequential uid=vn9m3eZW ops=[_Op(run, 3r3MYv)]) running: docker --host=tcp://localhost.localdomain:2376 --tlsverify --tlscacert=/home/vagrant/src/radiasoft/sirepo/run/docker_tls/localhost.localdomain/cacert.pem --tlscert=/home/vagrant/src/radiasoft/sirepo/run/docker_tls/localhost.localdomain/cert.pem --tlskey=/home/vagrant/src/radiasoft/sirepo/run/docker_tls/localhost.localdomain/key.pem run --attach=stdin --cpus=1 --init --interactive --memory=1g --name=srj-s-vn9m3eZW --network=host --rm --ulimit=core=0 --ulimit=nofile=1024 --user=1000 --volume=/home/vagrant/src:/home/vagrant/src:ro --volume=/home/vagrant/.pyenv:/home/vagrant/.pyenv:ro --volume=/home/vagrant/.local:/home/vagrant/.local:ro --volume=/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW:/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW radiasoft/sirepo:dev /bin/bash -l
```

This shows the `docker run` command that was used to start the agent. The
`--host` flag will show you the host that the container is being run on (ex
`--host=tcp://localhost.localdomain:2376`). You'll need to ssh into that host to
access the logs.

Once on the host you can retrieve logs for a container using journald and the
container name. For example, `journalctl CONTAINER_NAME=srj-s-vn9m3eZW`.

### Sbatch (NERSC)
Sbatch is the trickiest of agents to debug. Because agents run as the user who
requested the agent we don't have access to their logs. If you are debugging a
job you ran as yourself on NERSC you can ssh into Cori and view your own log
files. The sbatch agent's working directory is `$SCRATCH/sirepo-<env>`. For
example, `$SCRATCH/sirepo-dev`. A log file
(`$SCRATCH/sirepo-<env>/job_agent.log`) will be created and logs written to it.

When an Sbatch agent is started it checks to see if there is an existing
`job_agent.log`. If there is one it copies it over to the supervisor db and
outputs it in a file named
[`<datetime>-remote.log`](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/sbatch.py#L158). In
addition if there is any output created when starting the agent (there shouldn't
be but might be on error). Then it stores the the output in a file named
[`<datetime>-start.log`](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/sbatch.py#L158). Both
of these files are place in
`<srdb-root>/user/<user-id>/agent-sbatch/<sbatch-hostname>/<datetime-remote||start>.log`.

## Tracking the flow of a request
Below is a walkthrough of a run simulation request and how to track its progress
across the system. For this demo I'll use a local agent. For Docker and sbatch
the only difference is you'll need to locate the `job_agent.log` for those
specific agent types as described above.

1. An incoming request to the Flask server<br/>
```text
Feb 24 21:39:10 15897     3 ../sirepo/job_api.py:183:_request api=api_runSimulation runDir=/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport computeJid=LoIEQ6fa-Mtk0hZyj-heightWeightReport
```
2. An incoming request to the job supervisor (runDir and computeJid matches flask request).<br/>
```text
Feb 24 21:39:11 14458     0 sirepo/pkcli/job_supervisor.py:173:_incoming class=<class 'sirepo.job_supervisor.ServerReq'> content={'analysisModel': 'heightWeightReport', 'api': 'api_runSimulation', 'computeJid': 'LoIEQ6fa-Mtk0hZyj-heightWeightReport', 'computeJobHash': 'ae629e4c20b23a65c1ca5bcea480334a', 'computeJobSerial': 0, 'computeModel': 'heightWeightReport', 'data': {<SNIP>}, 'isParallel': False, 'jobRunMode': 'sequential', 'reqId': 'ZMCMHyAFVrgMResV45Tm98PfUXTpas0w', 'runDir': '/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport', 'serverSecret':<REDACTED>, 'simulationId': 'Mtk0hZyj', 'simulationType': 'myapp', 'simulation_lib_dir': '/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/lib', 'uid': 'LoIEQ6fa', 'userDir': '/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa'}
```
3. The creation of a ServerReq (computeJid matches incoming request).<br/>
```text
Feb 24 21:39:11 14458     0 sirepo/job_supervisor.py:206:receive ServerReq(api_runSimulation, LoIEQ6fa-Mtk0hZyj-heightWeightReport)
```
4. The creation of an op (runDir matches).<br/>
```text
Feb 24 21:39:11 14458     0 sirepo/job_supervisor.py:619:__init__ self=_Op(run, bYkV3a) runDir=/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport
```
5. The start of an agent (uid matches).<br/>
```text
Feb 24 21:39:11 14458     0 sirepo/job_driver/__init__.py:73:__init__ self=LocalDriver(agentId=FMLcAs kind=sequential uid=LoIEQ6fa ops=[])
```
6. An incoming message from the agent letting us know that it is started (agentId matches).<br/>
```text
Feb 24 21:39:12 14458     0 sirepo/pkcli/job_supervisor.py:173:_incoming class=<class 'sirepo.job_driver.AgentMsg'> content={'agentId': 'FMLcAswdbKmy8khkOyVrdiDEaiHUjuJo', 'opName': 'alive'}
```
7. The sending of the run op that was created above (opId matches).<br/>
```text
Feb 24 21:39:12 14458     0 sirepo/job_driver/__init__.py:243:send self=LocalDriver(agentId=FMLcAs kind=sequential uid=LoIEQ6fa ops=[_Op(run, bYkV3a)]) op=_Op(run, bYkV3a) runDir=/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport
```
8. The agent received the op (again opId matches).<br/>
```text
Feb 24 21:39:12 14644     0 ../../../../../sirepo/pkcli/job_agent.py:208:_op op=run opId=bYkV3a runDir=/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport
```
9. The agent replying to the run op (agentId and opId match).<br/>
```text
Feb 24 21:39:12 14458     0 sirepo/job_driver/__init__.py:338:_receive self=LocalDriver(agentId=FMLcAs kind=sequential uid=LoIEQ6fa ops=[_Op(run, bYkV3a)]) opName=run opId=bYkV3a
```
10. The start of the job_cmd in the runDir (runDir matches)<br/>
```text
Feb 24 21:39:12 14644     0 ../../../../../sirepo/pkcli/job_agent.py:760:start cmd=('/bin/bash', '-l') stdin=b"source $HOME/.bashrc
set -e
mkdir -p '.'
cd '.'
pyenv shell py2
export SIREPO_MPI_CORES='1'
export SIREPO_SIM_DATA_LIB_FILE_URI=''
export PYKERN_PKCONFIG_CHANNEL='dev'
export PYKERN_PKDEBUG_CONTROL='.*'
export PYKERN_PKDEBUG_OUTPUT=''
export PYKERN_PKDEBUG_REDIRECT_LOGGING=''
export PYKERN_PKDEBUG_WANT_PID_TIME='1'
export SIREPO_FEATURE_CONFIG_JOB='1'
export PYTHONPATH=''
export PYTHONSTARTUP=''
export PYTHONUNBUFFERED='1'
export SIREPO_AUTH_LOGGED_IN_USER='LoIEQ6fa'
export SIREPO_JOB_VERIFY_TLS='False'
export SIREPO_JOB_MAX_MESSAGE_SIZE='100000000'
export SIREPO_JOB_PING_INTERVAL_SECS='120'
export SIREPO_JOB_PING_TIMEOUT_SECS='240'
export SIREPO_SRDB_ROOT='/home/vagrant/src/radiasoft/sirepo/run'
exec 'sirepo' 'job_cmd' '/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport/in-BM6b8nfbOmrsK8PQxMaJlmH9e9nEsI6G.json'
"
```
11. The agent reading in from the job_cmd that the run is complete (jid, op_id, and run_dir match)<br/>
```text
Feb 24 21:39:15 14644     0 ../../../../../sirepo/pkcli/job_agent.py:816:_read_stream cmd=_Cmd(jid=LoIEQ6fa-Mtk0hZyj-heightWeightReport op_id=bYkV3a job_cmd=compute run_dir=/home/vagrant/src/radiasoft/sirepo/run/user/LoIEQ6fa/myapp/Mtk0hZyj/heightWeightReport) stdout=b'{"state":"completed"}
```
12. The message received by the supervisor that the run is complete (agentId and
opId match)<br/>
```text Feb 24 21:39:15 14458 0
sirepo/job_driver/__init__.py:338:_receive self=LocalDriver(agentId=FMLcAs
kind=sequential uid=LoIEQ6fa ops=[_Op(run, bYkV3a)]) opName=run opId=bYkV3a ```
