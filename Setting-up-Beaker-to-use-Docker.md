Beaker supports using a [docker hypervisor](https://github.com/puppetlabs/beaker/blob/master/lib/beaker/hypervisor/docker.rb). 

## Caveats 

Note: the `2.1.0` release has the following bug:

```
/opt/rubies/2.0.0-p451/lib/ruby/gems/2.0.0/gems/beaker-2.1.0/lib/beaker/logger.rb:174:in `convert': undefined method `chars' for :post:Symbol (NoMethodError)
	from /opt/rubies/2.0.0-p451/lib/ruby/gems/2.0.0/gems/beaker-2.1.0/lib/beaker/logger.rb:169:in `block in convert'
	from /opt/rubies/2.0.0-p451/lib/ruby/gems/2.0.0/gems/beaker-2.1.0/lib/beaker/logger.rb:168:in `map'
	from /opt/rubies/2.0.0-p451/lib/ruby/gems/2.0.0/gems/beaker-2.1.0/lib/beaker/logger.rb:168:in `convert'
```

However, as of the `2.2.0` release, it works like a charm.

## Why?

Using docker as a hypervisor significantly speeds up the provisioning process, as you don't have to spin up an entire VM to run the tests, which has significant overhead. 

## How?

So first of all, install Docker using the instructions [here](https://docs.docker.com/installation/#installation). 

In the real world, it's generally seen as [bad practice to have sshd running in a Docker container](http://blog.docker.com/2014/06/why-you-dont-need-to-run-sshd-in-docker/). However, for the purpose of a disposable test instance, we're not going to worry about that!

So, lets say I wanted a Debian 7/Wheezy machine to run our acceptance tests on, we can make a nodeset file like so:

```yaml
HOSTS:
  debian-7:
    roles:
      - master
    platform: debian-7-amd64
    image: debian/debian:7.3
    hypervisor: docker
    docker_cmd: '["/sbin/init"]'
    docker_image_commands:
      - 'apt-get install -yq lsb-release wget net-tools ruby rubygems ruby1.8-dev libaugeas-dev libaugeas-ruby ntpdate locales-all'
      - 'REALLY_GEM_UPDATE_SYSTEM=1 gem update --system --no-ri --no-rdoc'
    # This stops the image from being deleted on completion, speeding up the process.
    docker_preserve_image: true
CONFIG:
  type: foss
  log_level: debug
```

Then you run your beaker tests.

For this example made a new docker nodeset file in the [puppetlabs-inifile](https://github.com/puppetlabs/puppetlabs-inifile) repo and ran the ini_setting_spec.rb spec:

```bash
$ bundle exec rspec spec/acceptance/ini_setting_spec.rb
Hypervisor for debian-7 is docker
Beaker::Hypervisor, found some docker boxes to create
Provisioning docker
provisioning debian-7
Creating image
Dockerfile is         FROM debian:7.4
          RUN apt-get update
          RUN apt-get install -y openssh-server openssh-client curl ntpdate lsb-release
        RUN mkdir -p /var/run/sshd
        RUN echo root:root | chpasswd
RUN apt-get install -yq lsb-release wget net-tools ruby rubygems ruby1.8-dev libaugeas-dev libaugeas-ruby ntpdate locales-all
RUN REALLY_GEM_UPDATE_SYSTEM=1 gem update --system --no-ri --no-rdoc
        EXPOSE 22
        CMD ["/sbin/init"]
```

This step may take a while, as Docker will have to download the image. The subsequent runs will be a lot faster (as long as `docker_preserve_image: true` has been enabled).

For example, running this took 5 minutes to download and setup the `debian:7.4` image, but runs instantly the second time.

You should then see something like:

```
Creating container from image 3a86e5aba94d
post
/v1.15/containers/create
{}
{"Image":"3a86e5aba94d","Hostname":"debian-7"}
Starting container b8b31702b34b4aedd137c8a6a72fe730560bb00533e68764ba6263405f9244e4
post
/v1.15/containers/b8b31702b34b4aedd137c8a6a72fe730560bb00533e68764ba6263405f9244e4/start
{}
{"PublishAllPorts":true,"Privileged":true}
Using docker server at 192.168.59.103
get
/v1.15/containers/b8b31702b34b4aedd137c8a6a72fe730560bb00533e68764ba6263405f9244e4/json
{}

node available as  ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no root@192.168.59.103 -p 49155
```

The tests should then run as normal from there.