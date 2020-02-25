# Job system architecture overview
Below is an overview of the architecture of the job system. You'll find information on the components that make up the system. As well as information on where to start looking when you encounter bugs and areas for improvement.

## Components of the system
### Flask server
The flask server is the entry point from the GUI into the backend.

Some requests are responded to without ever leaving flask (the api's in [server.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/server.py)). These api's are ones that don't interact with the db at all (ex. api_homePage) or those that interact with the db but don't involve running a simulation (ex. api_deleteSimulation). 

Other requests are sent on the job system (the api's in [job_api.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py)). These api's involve running simulations (ex. api_runStatus) or requests that need to make it to remote agents (ex. api_sbatchLogin). 

The bulk of the work of the Flask server with regards to the job system is permissions and translating incoming requests into [requests](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py#L194) the job system can interpret. Each incoming http request results in [one outgoing](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/job_api.py#L184) http request to the job supervisor.

### Job supervisor
The job supervisor is the "brains" of the job system. It brokers messages between all other components, it starts agents, and implements a great deal of the business logic. If you are interested in modifying how jobs are executed or wondering why a job is not executing properly this is a good place to start.

### [pkcli/job_supervisor.py](https://github.com/radiasoft/sirepo/blob/fed25c9fc67a2306ce63674a93e530453f7e027e/sirepo/pkcli/job_supervisor.py)
