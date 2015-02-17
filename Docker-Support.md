This option allows for testing against Docker containers. 

### Basic docker hosts file ###
The base image to use for the container is named by the image key.

    HOSTS:
      ubuntu-12-10:
        platform: ubuntu-12.10-x64
        image: ubuntu:12.10
        hypervisor: docker
    CONFIG: 
      type: foss

### Docker hosts file, with image modification ###
You can specify extra commands to be executed in order to modify the image with the `docker_image_commands` key.

    HOSTS:
      ubuntu-12-10: 
        platform: ubuntu-12.10-x64 
        image: ubuntu:12.10 
        hypervisor: docker 
        docker_image_commands: 
          - 'apt-get install -y myapp' 
          - 'myapp --setup' 
    CONFIG: 
      type: foss

### Docker hosts files, with modified start commands ###
By default the docker container just runs an sshd which is adequate for 'puppet apply' style testing. You can specify a different command to start with the `docker_cmd` key. This gives you scope to run something with more service supervision baked into it, but it is is important that this command starts an sshd listening on port 22 so that beaker can drive the container.

    HOSTS: 
      ubuntu-12-10: 
      platform: ubuntu-12.10-x64 
      image: ubuntu:12.10 
      hypervisor: docker 
      docker_cmd: '["/sbin/init"]' 
    CONFIG: 
      type: foss

### Preserve Docker image ###
Unless the image configuration changes you might want to keep the Docker image for multiple spec runs. Use `docker_preserve_image` option for a host.

    HOSTS: 
      ubuntu-12-10: 
      platform: ubuntu-12.10-x64 
      image: ubuntu:12.10 
      hypervisor: docker 
      docker_preserve_image: true
    CONFIG: 
      type: foss
