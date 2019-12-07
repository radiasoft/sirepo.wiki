# Developing Sirepo

Sirepo is fully open source as are all its codes. We are happy to support
you, just submit an issue if you have questions.

Sirepo runs on Linux. We use [Vagrant](https://www.vagrantup.com)
and [VirtualBox](https://www.virtualbox.org). You will need to install
Vagrant/Virtualbox manually before doing anything below.

We deploy using [Docker](https://hub.docker.com/r/radiasoft/sirepo/).

We rely heavily on a simple curl installer structure in our
[download repo](https://github.com/radiasoft/download). If you are not
comfortable with curl installers, please feel free to follow the
[installer scripts](https://github.com/radiasoft/download/tree/master/installers)
mentioned below.

If you use a Mac, read on. Otherwise, skip to [PC Install](#pc-install).
We use Macs so they are the best supported.

Once installed, [run the server](#single-server-execution).

## Server-side Technologies

* [python](https://www.python.org/) programming language
* [Flask](http://flask.pocoo.org/) lightweight web server framework
* [OpenMPI](https://www.open-mpi.org/) parallel computing

## Client-side Technologies

* [AngularJS](https://angularjs.org/) web framework
* [Bootstrap](https://getbootstrap.com/docs/3.3/) web framework
* [D3](https://d3js.org/) visualization components

## Mac Install

Once Vagrant is installed, run the [vagrant-sirepo-dev installer](https://github.com/radiasoft/download/blob/master/installers/vagrant-sirepo-dev/radiasoft-download.sh) on your Mac:

```sh
mkdir v
cd v
curl radia.run | vagrant_dev_no_nfs_src=1 bash -s vagrant-sirepo-dev
vagrant ssh
```

The directory must be named "v", which will be used as a basis
for the hostname `v.radia.run`. The rest of this page assumes
`v.radia.run` is the hostname.

The `vagrant_dev_no_nfs_src=1` turns off sharing `~/src` between the
host (Mac) and guest (VM). This depends on how you develop. If you
would like to use an IDE like PyCharm, you might want to share `~/src`
with the VM. This way you can edit files locally on your Mac. In this case,
you would use the command:

```sh
curl radia.run | bash -s vagrant-sirepo-dev
```

If you do this, you may want to have a symlink on your mac from
`/home/vagrant` to `/Users/<your-user>` so that you can directly
reference file names in error messages output by sirepo. Make sure `/home`
on your Mac is `chmod 755`.

The host defaults to `v.radia.run` (ip 10.10.10.10). You can also
specify a different host as an argument to `vagrant-sirepo-dev`, e.g.

```sh
curl radia.run | bash -s vagrant-sirepo-dev my-host.example.com
```

Next step: [Single Server Execution](#single-server-execution).

## PC Install

You can develop on Windows or Linux with Vagrant. You just have to run the
install manually.

Linux Note: Always use the repos configured by [vagrantup.com](https://www.vagrantup.com)
and [virtualbox.org](https://www.virtualbox.org), and not the default that
comes with your distro. We know for sure that Ubuntu's VirtualBox doesn't work
properly.

Once you have installed VirtualBox and Vagrant, create a directory, and use this Vagrantfile:

```ruby
# -*-ruby-*-
Vagrant.configure("2") do |config|
    config.vm.box = "fedora/27-cloud-base"
    config.vm.hostname = "v.radia.run"
    config.vm.network "private_network", ip: "10.10.10.10"
    config.vm.provider "virtualbox" do |v|
        v.customize ["guestproperty", "set", :id, "/VirtualBox/GuestAdd/VBoxService/--timesync-set-threshold", 5000]
        # https://stackoverflow.com/a/36959857/3075806
        v.customize ["setextradata", :id, "VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled", "0"]
        # If you see network restart or performance issues, try this:
        # https://github.com/mitchellh/vagrant/issues/8373
        # v.customize ["modifyvm", :id, "--nictype1", "virtio"]
        #
        # Needed for compiling some the larger codes
        v.memory = 8192
        v.cpus = 4
    end

    config.ssh.forward_x11 = false
    # https://stackoverflow.com/a/33137719/3075806
    # Undo mapping of hostname to 127.0.0.1
    config.vm.provision "shell",
        inline: "sed -i '/127.0.0.1.*v.radia.run/d' /etc/hosts"
end
```

Then install the vbguest plugin:

```sh
> vagrant plugin install vagrant-vbguest
```

This will make sure your time on the machine stays up to date, and
also allow you to mount directories from the host.  Once the plugin is
installed, run:

```sh
> vagrant up
```

Once booted:

```sh
> vagrant ssh
```

And inside the guest VM run the
[redhat-base installer](https://github.com/radiasoft/download/blob/master/installers/redhat-base/radiasoft-download.sh):

```sh
$ curl radia.run | bash -s redhat-dev
$ exit
```

This sets up a lot of environment so logging out is a good idea, then login again and
run the [sirepo-dev installer](https://github.com/radiasoft/download/blob/master/installers/sirepo-dev/radiasoft-download.sh):

```sh
$ vagrant ssh
$ curl radia.run | bash -s sirepo-dev
$ exit
```

This installs all the codes used by sirepo, and it's fully automatic so
go have lunch, and it will be done. Make sure you `exit`, because you
will need to refresh your login environment.

Next step: [Single Server Execution](#single-server-execution).

## Simple Server (Local Job) Execution

Once installed by one of the methods above, you will have a
sirepo development environment. To run sirepo locally, run:

```sh
$ cd ~/src/radiasoft/sirepo
$ sirepo service http
```

Vagrant sets up a private network. You can access the server at
[http://v.radia.run:8000](http://v.radia.run:8000). However, some
networks block resolutions to private internet addresses so you
may have to visit [http://10.10.10.10:8000](http://10.10.10.10:8000).

## Remote Job Execution

The `sirepo service http` setup is used for basic application
development using the
[local job driver](https://github.com/radiasoft/sirepo/blob/482f70ee7ac069f1182b8a006339e44e1b0be86b/sirepo/job_driver/local.py),
but we are migrating to requiring a `job` environment
[$SIREPO_FEATURE_CONFIG_JOB](https://github.com/radiasoft/sirepo/blob/482f70ee7ac069f1182b8a006339e44e1b0be86b/sirepo/feature_config.py)
for all workflows.

The job environment consists of four process components:

1. Py2 Flask server
   [`sirepo service http`](https://github.com/radiasoft/sirepo/tree/master/sirepo/pkcli/service.py)
   which receives messages from the GUI

2. Py3 Tornado supervisor
   [`sirepo job_supervisor`](https://github.com/radiasoft/sirepo/tree/master/sirepo/pkcli/job_supervisor.py)
   which brokers messages between the server and agents
3. Py3 Tornado agents (`sirepo job_agent`), started by
   [job drivers](https://github.com/radiasoft/sirepo/tree/master/sirepo/job_driver)
   which execute jobs in different environments
4. Py2 CLI job commands (`sirepo job_cmd`), started by agents, which
   run the `template` functions.

The job supervisor environment can support executing codes in a local
process, in Docker, on a Slurm cluster, and at NERSC (assuming the
user has credentials for accessing NERSC).

You need a py3 virtual environment. You should have this with a fresh
install of `radia_run vagrant-sirepo-dev`. The VM must have the
private IP of `v.radia.run`, i.e. install it in `~/v`. This VM will be
the NFS server for `v8.radia.run`, the remote agent.

Start the `server` in py2 environment:
```sh
$ PYENV_VERSION=py2 bash etc/run-server.sh
```

Start the `job_supervisor` in py3 environment:

```sh
# you can add the argument `nersc` to the command to have
# the agent and jobs run on nersc
$ PYENV_VERSION=py3 bash etc/run-supervisor.sh
```

You can modify the environment variables in the run*.sh scripts
to configure which execution environment (ex docker) is used.

## Setting up a local Slurm dev environment
To ease testing for running jobs on NERSC we've created a vm that
emmulates the NERSC environment (has Slurm installed). In order to
get this setup you'll need to add another vm (v8).
```sh
$ mkdir ~/v8 # do this on your host computer
$ cd ~/v8
$ radia_run vagrant-sirepo-dev
$ vssh
> radia_run slurm-dev # do this in the new v8 vm
```
This should setup the vm with slurm installed. To verify
slurm is working
```sh
$ sudo su -
# systemctl status slurmd # -> should be active
# systemctl status slurmctld # -> should be active
```

The code assumes that you'll be running the server and supervisor
on the `v` vm.

## Codeless Server Execution

You can run Sirepo without any of the scientific codes it supports
by running the server this way:

```sh
$ SIREPO_FEATURE_CONFIG_SIM_TYPES=myapp sirepo service http
```

This runs the demo app, which is available at the following link:
[http://v.radia.run:8000/myapp](http://v.radia.run:8000/myapp).

## Full Stack Development (celery)

The `sirepo service http` setup is used for basic application development.
However, if you want to test the full stack workflow, you'll need to start
all the support processes and configure them.

If Docker is not installed, you will need to install Docker in your VM as follows:

```sh
vagrant ssh
radia_run redhat-docker
logout
vagrant reload
vagrant ssh
radia_run redhat-docker
logout
vagrant ssh
```

At this point, Docker will be setup.

Set up a few environment variables:

```sh
export PYKERN_PKDEBUG_REDIRECT_LOGGING=1 PYKERN_PKDEBUG_WANT_PID_TIME=1
```

Then run each of the following commands in separate windows:

```sh
sirepo service rabbitmq
SIREPO_CELERY_TASKS_CELERYD_CONCURRENCY=2 SIREPO_MPI_CORES=4 sirepo service celery
SIREPO_SERVER_JOB_QUEUE=Celery sirepo service uwsgi
sirepo service nginx_proxy
sirepo service flower
```

[nginx](http://nginx.org) will listen on port 8080 so you can browse
Sirepo at [http://v.radia.run:8080](http://v.radia.run:8080). The
middle tier [uwsgi](http://uwsgi-docs.readthedocs.io) server
will start on port 8000.

The last process starts [Flower](http://flower.readthedocs.io),
which allows you to monitor [Celery](http://www.celeryproject.org).
You can visit [http://v.radia.run:5555](http://v.radia.run:5555)
to see the workers, tasks, processes, queues, etc.

You can also visit
[RabbitMQ's Management Plugin](https://www.rabbitmq.com/management.html)
on this URL:
[http://v.radia.run:15672](http://v.radia.run:15672).

## Updating VM

As user vagrant:

```sh
radia_run sirepo-dev
```

If radia_run fails, run with debug:

```sh
radia_run debug sirepo-dev
```
