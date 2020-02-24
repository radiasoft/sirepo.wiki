# Debugging the job system
Debugging the job system involves looking at logs for the Flask server, job supervisor, and agent(s). Agents in the local, Docker, and Sbatch execution modes all write their logs messages to different locations but interpretation of the logs is generally the same. Below you'll find instructions for debugging the job system independent of the type of agents running and below that you'll find specific instructions for the different types of agents.

## General debugging of the job system
Regardless of the type of agent in use, the Flask server and the job supervisor are debugged in the same manner. In addition, the keys you'll use to track the flow of messages across the system are the same. These id's identify a compute job (computeJid), a user (uid), a location where a simulation is run (runDir), an operation (opIds), and an agent (agentId).

Across the system we try to use the pkdebug_str() (ex [for a ServerReq](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L119)) method to format the string representation of objects. This method is similar to __str__ except [it passes through](https://github.com/radiasoft/pykern/blob/7f53a2d8647699dcf6384f1627d5c6a57e999ddc/pykern/pkdebug.py#L624) our truncation and redaction logging system.

## The Flask server
The Flask server is usually the least interesting/buggy place to look when debugging the job system. The bulk of its work is to translate request to properly formatted messages for the job supervisor. It is the place where some keys that will be used throughout the system (ex computeJid and uid) are [put on the request](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py#L194).

In the logs you will see messages like:
```text
Feb 24 15:50:33  3412   126 ../sirepo/job_api.py:182:_request api=api_simulationFrame runDir=/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW/srw/i9btqxdR/multiElectronAnimation
``` 
These tell you what api was requested (ex `api_simulationFrame`) and the runDir (ex `/home/vagrant/src/radiasoft/sirepo/run/user/vn9m3eZW/srw/i9btqxdR/multiElectronAnimation`) in use. In the path to the runDir you will find the user id (`.../user/<user-id>`; vn9m3eZW in the message above), the simulation type (`.../<user-id>/<simulation-type>`; srw in the message above), simulation Id (`.../<simulation-type>/<simulation-id>`; i9btqxdR in the message above), and compute model (`.../<simulation-id>/<compute-model>`; multiElectronAnimation in the message above). These ids can be used to look in the database yourself at the files related to the buggy simulation and to get the initial few keys to  track the flow of messages.

## The job supervisor
The job supervisor is the broker of all messages in the system. It is likely the most important place to read logs when debugging the job system.

### Supervisor db files
For each simulation the supervisor uses the computeJid (compute job id) as the "primary key" to [keep track of the simulation](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L181) (see the computeJid section below for more details on this key; TODO link to doc).

The supervisor keeps a record of every computeJid and [metadata](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L262) about the it (ex start time, status). It [persists this data](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L292) to the database in json files. The filename for each file is the computeJid. The files also contain a list of historic runs of the computeJid with a few of the most important [metadata fields](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L39).

The files are persisted in [`<srdb-root>/supervisor-job/<compute-jid>.json`](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L77).

These files are most useful when you want to know what the supervisor think the status of a job is (ex you expected the job to run but the supervisor thinks it is completed).

### Supervisor log messages.
The supervisor log messages are crucial in debugging the system. In development they are written to stdout and on production they are written to journald (TODO rn how to find them?). 

For the purpose of this guide we will also include any messages written by the drivers (ex [this](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L243)) as "supervisor" message since they are written to the same stdout stream as the supervisor.

In order to track the flow of messages across the asynchronous distributed system we output keys (ex computeJid) with each message that will let you identify it and any messages related to it. Below are the most important keys.

#### Important Id's
##### computeJid
Each simulation corresponds to a computeJid. The supervisor [keeps a record](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L181) of every computeJid and uses them as the first level of separation for requests. [Compute jid's are composed of](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/sim_data/__init__.py#L395) a user id, simulation id, and compute model each separated by a dash (ex `vn9m3eZW-i9btqxdR-fluxReport.json`).

##### agentId
Agent Ids uniquely identify an instance of an agent. They are [assigned to each agent](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_driver/__init__.py#L51) for the life of the system. Even if an agent is killed (or crashes) and is restarted it will still have the same agentId. Each outgoing message to an agent uses the agentId to pick the agent to send the message to and every incoming message will have an agent Id letting the supervisor know which agent the message is from.

##### opId
Op ids uniquely identify [an instance of an op](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_supervisor.py#L613). The op ids are the primary key used to identify messages between the supervisor and the agent. An opId maps one to one or one to many to messages. An opId is an "operation" (ex run a simulation) which may result in one or more messages (ex the simulation is started and in a subsequent message here is the status of it). 

### Local

