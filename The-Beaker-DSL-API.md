Beaker is documented using <a href = "http://yardoc.org/">Yard</a>, and is browsable here: <a href = "http://rdoc.info/github/puppetlabs/beaker/master/frames">Beaker API</a>.

##Highlighted DSL Functions With Examples

###test_name & step: Identifying a Test and a Test Step

Beaker considers a single Ruby (.rb) file to be a test.  Each test should begin with a `test_name` that will be used to identify the test in the Beaker logs:

    test_name "Puppet Master: Verify auth.conf does not contain 'auth no' settings"

Different stages of a test can be identified using the `step` command, which will help with readability:

    step "Master: get auth.conf file contents"

###confine: Running Tests Only on Specific Platforms

Puppet can be installed and run on a large variety of platforms.  Some bugs only appear on specific platforms and tests for those bugs should be written tailored to run on those platforms.

Beaker supports the `confine` command that confines the running of a test to given requirements.  Confine should be called after the test_name is defined and before any other test code, or as part of a code block.

* Run everywhere, except for 'solaris' boxes

        confine :except, :platform => 'solaris'

* Run everywhere, except for 'windows' boxes

        confine :except, :platform => 'windows'

* Run only on 'debian'

        confine :to, :platform => 'debian'

* Run this block only on 'solaris'

        confine :to, :platform => 'solaris' do |solaris|
          on( solaris, 'zonename' ) =~ /global/
        end

###options: Accessing all current Beaker settings

Once Beaker has processed all command line options, host configuration options, option file options and environment options they are all gathered into a variables called `options`.  Internally, `options` is a special Ruby Hash format that treats Strings and Symbols as interchangeable - so you may either refer to `options['type']` or `options[:type]`.  Alterations to the `options` hash in a test will be carried over to subsequent tests.  `options` is accessible to all tests.

* Access the options hash

        options['consoleport'] == 443
        if options[:type] =~ /pe/
        options['pe_ver']
        unless options['type'] =~ /upgrade/

###on: Running Commands on Your SUTs

Beaker provides the means to run arbitrary commands on the SUTs.  These can be accessed as a group, individually or by role.

    hosts.each do |h|
      on h, 'echo hello'
    end
    on hosts, 'echo hello'
    on master, 'echo hello'
    on database, 'echo hello'
    on dashboard, 'echo hello'
    on agents, 'echo hello'

You can also access `stdout`/`stderr`/`exitcode` from the command run.

    hosts.each do |h|
      on h, "echo hello" do |result|
      puts result.exit_code
    end
    os = on( host, facter('operatingsystem')).stdout.strip

###install_pe: Installing PE

PE installation is included in the Beaker API.

Prerequisite:

* `pe_dir` - defined either per-host in the hosts configuration file or in the ENV var 'pe_dist_dir'

Optional:

* `pe_ver` - defined either per-host in the hosts configuration file, defaults to using the version in the LATEST file 

Example installation code (download: install.rb)

    test_name "Installing Puppet Enterprise" do
      install_pe
    end

###upgrade_pe: Upgrading PE

PE upgrade is included in the Beaker API

Prerequisite:

* PE has been installed on the SUTs
* `pe_ver` - defined per-host in the hosts configuration file, or set by first using the `install_pe` command

Example upgrade code (download: upgrade.rb)

    test_name "Upgrade Puppet Enterprise" do
      install_pe
      upgrade_pe( 'http://webaddress.of.build.dir' )
    end

###puppet, facter & hiera: Using Puppet/Facter/Hiera

Beaker provides API helper function for these programs:

* `puppet`

        on master, puppet("node_vmware list --timeout=#{timeout} --folder=#{folder}"), :acceptable_exit_codes => [ 0 ])

* deprecated puppet commands (please don't use these)

        on master, puppet_cert("sign #{cert_name}"), :acceptable_exit_codes => [0,1,24]
        on hosts, puppet_apply('--verbose'), :stdin => manifest
        on master, puppet_master("--configprint all | tr -d \" \"")on master, puppet_agent('--configprint ssldir')
        on master, puppet_kick('-p 10 -t remotefile')
        on hosts, puppet_resource('user luke')
        on dashboard, puppet_doc('--outputdir /tmp/rdoc --mode rdoc /path/to/manifests)
        on database, puppet_filebucket('backup /etc/passwd')

* `facter`

        os = on( host, facter('operatingsystem')).stdout.strip

* `hiera`

        on master, hiera("http_port"), :acceptable_exit_codes => [0]

###scp_to: Move files to the SUTs

Beaker provides the means to move files from the local controller box (the box that triggered the Beaker test) to individual or all SUTs.

* To a single host:

        scp_to master, '/etc/plharness/fog', '/root/.fog'

* To all hosts:

        scp_to hosts, '/etc/plharness/fog', '/root/.fog'

###scp_from: Move files from the SUTs

Beaker provides the means to move files from the SUTs to the local controller box (the box that triggered the Beaker test)

* From a single host:

        scp_from dashboard, '/root/.fog', '/etc/plharness/fog'

* From all hosts:

        scp_from hosts, '/root/.fog', '/etc/plharness/fog'

Warning: files with duplicate name will be silently overwritten on the destination box.

###create_remote_file: Create a file on a SUT from a provided string

Beaker supports the creation of files on the SUTs from a provided string.

* On a single host:

        install_test_packages = "I'm some file content!"
        create_remote_file dashboard, "#{pe_dist_dir}/install_test_packages.sh", install_test_packages

* On all hosts:

         install_test_packages = "I'm some file content!"
         create_remote_file hosts, "#{pe_dist_dir}/install_test_packages.sh", install_test_packages

###run_script_on: Run a local script on a SUT

You can run a script at a local file path (on the local controller box) and individual or all SUTs.

* On a single host:

        run_script_on master, "/path/to/script/file"

* On all hosts:

        run_script_on hosts, "/path/to/script/file"

###apply_manifest_on: Use the provided puppet manifest on the SUTs

Assuming that you have puppet installed on your hosts you can apply a given puppet manifest  (puppet apply manifest.string).  If you have not installed puppet these commands will error.

* On a single host:

        manifest = "file { '#{target}': source => '#{source}', ensure => present }"
        apply_manifest_on agent, manifest

* On all hosts:

        manifest = "file { '#{target}': source => '#{source}', ensure => present }"
        apply_manifest_on hosts, manifest

By default, `apply_manifest_on` will always report success (an `exit_code` of 0) even if the manifest fails to apply.  If you wish to have failures raised if the manifest doesn't execute correctly use the `:catch_failures` option.

* On a single host:

        manifest = "file { '#{target}': source => '#{source}', ensure => present }"
        apply_manifest_on agent, manifest, { :catch_failures => true }

###check_for_package: Determining if a package in installed on a SUT

You may need to know if a given package is install on the SUTs before you can test.  This Beaker command works with a single SUT and errors when more than a single host is provided.

* On a single host:

        if check_for_package master, 'ntpdate'

###install_package: Install a package on a SUT

Install a desired package on a SUT. This Beaker command works with a single SUT and errors when more than a single host is provided.

* On a single host:

        install_package master, 'ntpdate'

###upgrade_package: Upgrade a package on a SUT

Upgrade a package on a SUT, the package must already be install on the SUT.  This Beaker command works with a single SUT and errors when more than a single host is provided.

* On a single host:

        upgrade_package master, 'ntpdate'

###fact_on: Retrieve a fact from a SUT

A convenience method provided by Beaker to access a facter fact from a given host.  This Beaker command works with a single SUT and errors when more than a single host is provided.

* On a single host:

        os = fact_on master,'operatingsystem'

###shell, run_script, apply_manifest, fact, etc: Using the 'defaut' host

Beaker supports the use of a `default` host.  The `default` host is either identified by the role `default` in the host configuration file, or, if not specified, the host with the role `master`.  Beaker duplicates most API helper functions to be used by the default host.  This makes it easier to write tests that deal with a single node - where it would be cumbersome to continually have to identify the only host defined.

* Run a command on the default host:

        shell 'ntpdate'

* Run a script on the default host:

        run_script "/path/to/script"

* Apply a manifest on the default host:

        manifest = "file { '#{target}': source => '#{source}', ensure => present }"
apply_manifest manifest, { :catch_failures => true }

* Retrieve a fact from the default host

         os = fact 'operatingsystem'

##Let's Write A Test!
###The Task

Consider if mcollectived incorrectly spawned a new process with every puppet agent run on Ubuntu 10.04.  We need an acceptance test to check that a new process is not spawned and to ensure that this issue does not regress in new builds.

###Figure Out Test Steps

What needs to happen in this test:

* Install PE
* Restart mcollective twice
* Check to see if more than one mcollective process is running

###Install PE

We prefer to install PE once and then run a set of tests, so PE installation should not be part of the actual acceptance test.

    $ mkdir setup
    $ cd setup
    $ cat > install.rb << RUBY 
    test_name "Installing Puppet Enterprise" do
    install_pe      
    RUBY
    $ cd ..

###Restart mcollective twice

Here's our magic command that restarts mcollective:

    restart_command = "bash -c '[[ -x /etc/init.d/pe-mcollective ]] && /etc/init.d/pe-mcollective restart'"

###Check to see if more than one mcollective process is running

Here's our magic command that throws an error if more than one mcollective process is running:
```
process_count_check = "bash -c '[[ $(ps auxww | grep [m]collectived | wc -l) -eq 1 ]]'"
```
###Put it all together

Here's the finished acceptance test.
```
test_name "/etc/init.d/pe-mcollective restart check"

confine :except, :platform => 'solaris'
confine :except, :platform => 'windows'
confine :except, :platform => 'aix'

step "Make sure the service restarts properly"
hosts.each do |host|
  # Commands to execute on the target system.
  restart_command = "bash -c '[[ -x /etc/init.d/pe-mcollective ]] && /etc/init.d/pe-mcollective restart'"
  process_count_check = "bash -c '[[ $(ps auxww | grep [m]collectived | wc -l) -eq 1 ]]'"

  # Restart once
  on(host, restart_command) { assert_equal(0, exit_code) }
  # Restart again
  on(host, restart_command) { assert_equal(0, exit_code) }
  # Check to make sure only one process is running
  on(host, process_count_check) { assert_equal(0, exit_code) }
end
```
