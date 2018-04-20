
[/etc/nagios/] directory:
  [conf.d] serves as a mysite directory, as it contains service configs. 

    Slight differences ensure from version differences - Book is 3, we're using 4.

    Anything put within [conf.d] with a .cfg extension will be read into Nagios.

    Default configurations are stored within the objects folder. Backups should be given ANY file extension BUT .cfg.

    [nrpe.cfg] only affects the NRPE client.

    To view response times, [grep -iR check_interval * | more] whilst in the directory. Checks recursively.
    [/etc/nagios/objects/templates.cfg] has the default timers for this. By default, this value is 5 in our configs (difference from textbook?)
        Lines can be copied from the templates.cfg to the custom-named file within the conf.d directory.
    
     Config generation script link from Nicole: [wget https://raw.githubusercontent.com/nic-instruction/hello-nti-320/master/generate_config.sh] (May have to run [yum install wget -y])
     [./generate_config.sh <hostname> <ipaddr>]

(Forgot to continue notes until now)

    We defined how to mess with [contacts.cfg] for notifications.

    Cacti install process can be found here: [https://github.com/nic-instruction/hello-nti-320/blob/master/cacti_install.sh]
    Line 40: [vim] is supposed to be in front of the command.    