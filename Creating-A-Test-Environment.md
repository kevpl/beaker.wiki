##Creating a Test Environment

Hosts/Nodes/SUTs are defined in the --hosts (--config) file in Yaml format.  This file defines each node in the test configuration, including whatever hypervisor is used to control that particular node, the version of PE to install on the node and the directory in which the PE installation packages can be found.

Example hosts file:

    HOSTS:
      ubuntu-10-04-4-x64-master:
        roles:
          - master
          - agent
          - dashboard
          - database
        platform: ubuntu-10.04-amd64
        hypervisor : vagrant
        box: ubuntu-server-10044-x64-vbox4210
        box_url : http://puppet-vagrant-boxes.puppetlabs.com/ubuntu-server-10044-x64-vbox4210.box
        ip : 192.168.20.20
      ubuntu-10-04-4-x64-agent:
        roles:
          - agent
        platform: ubuntu-10.04-amd64
        hypervisor : vagrant
        box: ubuntu-server-10044-x64-vbox4210
        box_url : http://puppet-vagrant-boxes.puppetlabs.com/ubuntu-server-10044-x64-vbox4210.box
       ip : 192.168.21.21
    CONFIG:
      nfs_server: none
      consoleport: 443

##Vagrant Support
Currently, we provide a suite of pre-built, publicly available vagrant boxes for use in constructing tests: <a href = "http://puppet-vagrant-boxes.puppetlabs.com/">Puppet Labs Vagrant Boxes</a>.  You can use these boxes easily by pulling one of our [Example Vagrant Hosts Files](https://github.com/puppetlabs/beaker/wiki/Example-Vagrant-Hosts-Files).

##Other Hypervisors

Beaker also supports a variety of other hypervisors (fusion, vsphere, vcloud, ...) as described in the [README](https://github.com/puppetlabs/beaker/blob/master/README.md).  We do not currently provide any publicly available boxes used with other hypervisors.