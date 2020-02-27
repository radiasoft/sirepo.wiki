# Job system architecture overview
Below is an overview of the architecture of the job system. You'll
find information on the components that make up the system. As well as
information on where to start looking when you encounter bugs and
areas for improvement.

![sirepo ](images/job-supervisor-architecture.png)

## Components of the system
### Flask server
The flask server is the entry point from the GUI into the backend.

Some requests are responded to without ever leaving flask (the api's
in
[server.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/server.py)). These
api's are ones that don't interact with the [sirepo database
(srdb)](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/srdb.py#L23)
at all (ex. api\_homePage) or those that interact with the srdb but
don't involve running a simulation (ex. api\_deleteSimulation).

Other requests are sent on to the job system (the api's in
[job\_api.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py)). These
api's involve running simulations (ex. api\_runStatus) or requests
that need to make it to remote agents (ex. api\_sbatchLogin).

The bulk of the work of the Flask server with regards to the job
system is permissions and translating incoming requests into
[requests](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py#L194)
the job system can interpret. Each incoming http request results in
[one
outgoing](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py#L184)
http request to the job supervisor.

### Job supervisor
The job supervisor is the "brains" of the job system. It brokers
messages between all other components, it starts agents, and
implements a great deal of the business logic. If you are interested
in modifying how jobs are executed or wondering why a job is not
executing properly this is a good place to start.

The job supervisor runs as a separate unix process on the same server
as the Flask server

#### [pkcli/job\_supervisor.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_supervisor.py)
This is the entrypoint for developers to start the supervisor and for
incoming requests to the supervisor. The supervisor is run on top of a
Tornado web server. Tornado is an [async python webserver
framework](https://www.tornadoweb.org/en/stable/).

#### [job\_supervisor.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_supervisor.py)
This is the bulk of business logic of the job supervisor. When someone
says "job supervisor" this is likely the bit of code in they have in
their mind. It maps apis one to one with those defined in job\_api.py
and handles the business logic related to each one.

Things to take note of in job\_supervisor.py:</br>
- Each incoming request is routed to a [ComputeJob
  instance](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L179). These
  instances are identified by their computeJid.</br>
  - Each ComputeJob instance is recorded in the [supervisor-job database](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L260)
- Many requests (though not all). Result in [an
  op](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L462). These
  ops are what flow downstream of this system and ultimately are sent
  along to agents.</br>
- Each op [has a driver
  instance](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L484). Drivers
  are what talk to agents (drivers and agents are explained in detail
  below).</br>
- Once an incoming request is deemed valid (ex through checks like
  [this](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L339)). It
  is worked through a series of steps trying to gain resources until
  it is ultimately [sent to an
  agent](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L242). Resources
  are things like an [active websocket
  connection](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L221)
  with an agent, [compute
  resource](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L111)
  to run a simulation, etc. The loop is necessary because whenever we
  wait on a resource being available we [raise
  Awaited](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L112)
 , start the loop over, and make sure that the state assumptions we
  made above are still valid (ex. does the websocket still
  exist?). This is the nature of non-preemptable concurrent
  programming, any state above an await cannot be guaranteed to be the
  same below an await so it must be checked again. For more info on
  this read [this
  document](https://github.com/radiasoft/pykern/wiki/AsynchPython).</br>

#### Job drivers
Job drivers are the last component of the supervisor. I use the word
"last" because the final piece of code that a request goes through in
the supervisor is the driver code. Drivers handle the life-cycle of
agents as well as communicating with agents. There are different types
of drivers which communicate with their respective type of agents.

Each driver implementation is a subclass of the [DriverBase
class](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L43).

#### [job\_driver.local.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/local.py)
The local driver type starts agents that run as a [unix
process](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/local.py#L125)
on the same machine as the supervisor. This class of drivers are
usually used for local development.

#### [job\_driver.docker.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/docker.py)
The docker driver type starts agents that run [inside of a docker
container](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/docker.py#L160). This
class of drivers can be used for local development and they are what
we run in production.

#### [job\_driver.sbatch.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/sbatch.py)
The sbatch driver type starts agents that know how to execute jobs
using [Slurm](https://slurm.schedmd.com/documentation.html). It does
this by [shh'ing into a
machine](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/sbatch.py#L147)
that is running Slurm and executing Slurm commands to start the
job. You can run sbatch while developing (assuming you have slurm
installed) and we run it in production to talk with
[NERSC](https://docs.nersc.gov/systems/cori/).

### [Agents](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_agent.py)
Agents are the "workers" of the job system. They take commands from
the sueprvisor, run them, and report back the results.

Local and Docker agents are the same except for where they are running
(ex inside of a docker container).

Sbatch agents are slightly different because they must execute
commands talking to Slurm (ex
[prepare\_simulation](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_agent.py#L596).

Agent's communicate with the supervisor [using
websockets](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_agent.py#L151).

Once an agent is started they should remain alive with an active
websocket connection for the life of the system.

#### [Job cmd's](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_cmd.py)
Agent's execute job cmds. Job cmds directly interact with the codes
and can be run in py2 or py3.
