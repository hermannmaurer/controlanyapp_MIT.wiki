Welcome to the controlanyapp_MIT.d wiki!

A shell context driven user interface for admins and integrators - almost too easy to be true - minimize commands to remember in grouping them. This idea has emerged from my daily work as a solution integrator over many years being tired of stopping, starting, restarting, seing logs, testing and troubleshooting applications, Linux services remembering all details, shell commands and logs where they are. The information on how to operate the services via commandline should be on the server in a single configuration file per application and the configuration file itself should be the script to execute to guide you.

The REAL WORLD EXAMPLE below shows how controlanyapp was used for tinyproxy. The proxy service is part of a solution I am developing. And as a matter of fact it allows me to focus on my job instead of focusing how to operate the tinyproxy and related troubleshooting shell command as I often need to stop and start and lookup logs, verify if traffic is passing through... Even years later I don't need to remember much - as a matter of fact only the controlanyapp script name but not a single thing more. And again the configuration file is always the executable script at the same time.

This way of working is effective and scales to a high degree as the commandline tasks required to be known for your application are often identical from a abstract point of view. This is a concept supported and materialized by controlanyapp. Examples are: stop, start, restart, status and whatever comes into someone's mind and is needed. Those future tasks are requried by any application and once the concrete task to the alias is set in the script it can be executed as often as required any time and it can be chosen from a shell menu driven user interface.
Also a log is created recording timestamp and task execution. Enough of the words - try the self-extrang script and love it or hate it ... But be aware admin and user guides are too a high extent useless once you set up your controlanyapp scripts for your application to operate and troubleshoot and test and, and, and...

By the way controlapp.d is Perl driven, but you don't need to know much of it. Just manage in the @TASKS array your potential tasks line by line. Basically determine and note an alias name infront of "=>" and right of it a shell command as a future task to be executed, like you would type the command into a terminal for execution. Pipes, subshell, operaors all is allowed. The right value of "=>" is embedded in one of the Perl q() or qq() functions. q() is like single quote without and qq() with variable interpolation. This gives you freedom in using ' or " without the need of unsing escapes.

There is also a safety mechanism which needs to be managed in the task configuration. Example: safe => [1, qq(echo "Hurray you confirmed with yes!!")], normal => [0, qq(echo "I know you didn't have to confirm me being executed.")],

The 1 after the square bracket requires the user to confirm with an explicit y(es) to be executed. Puting the value 0 instead will execute the task without reconfirmation once chosen.
AND HOW TO GET STARTED?

    Transfer and execute on your Linux machine the self-extrating script. 1.1) The controlapp.d code which is plain readable Perl source code is copied into the /opt/CONTROL directory. 1.2) Under both /usr/local/bin and /usr/local/sbin directories is a logical link created referring to CONTROL_TEMPLATE.pl. If one of these directories is in the user's PATH it is simple to call for CONTROL_TEMPLATE.pl without directory name infront. Even simpler, by using "CONTROL_ " Linux PATH autocompleting. Linux administrators will know what I mean here. Verify if /usr/local/bin or /usr/local/sbin is part of the user's PATH environment variable: echo $PATH

    Create your controlapp.d executeable script: CONTROL_TEMPLATE.pl Usually I always start my script name with the prefix CONTROL_. Example: CONTROL_TEMPLATE.pl CONTROL_helloWorld.pl

    Adjust the script configuration to your needs. vim CONTROL_helloWorld.pl

    Call your script ./CONTROL_helloWorld.pl

zeile1
zeile2
zeile3
PREREQUISITES:

    PERL (no extra modules are required)

REAL WORLD EXAMPLE

#! /bin/perl

use strict; use warnings;

use lib qw( /opt/CONTROL/controlanyapp_MIT.d/module.d);
use Control::ScriptConnector;

################
# SETTINGS BEGIN
# our( $ID,@TASKS,$LOGPATH)

my $service="tinyproxy.service"; # specify systemctl service

our @TASKS= (
#key => [Safety question, task to execute on shell]
#falsetest => [0, qq(false)],
#truetest => [0, qq(true)],
start => [1, qq(sudo systemctl start $service)],
stop => [1, qq(sudo systemctl stop $service)],
status => [0, qq(systemctl status $service)],
restart => [1, qq(sudo systemctl restart $service)],
follow => [0, qq(journalctl -b -ef -u $service)],
dump => [0, qq(journalctl -b -e -u $service)],
catService => [0, qq(systemctl cat $service)],
tailf => [0, qq(sudo tailf /var/log/tinyproxy/tinyproxy.log)],
viconfig => [0, qq(sudo vim /etc/tinyproxy/tinyproxy.conf)],
tcpdump8888 => [0, qq(sudo tcpdump -i eth0 port 8888)],
tcpdumpnot22 => [0, qq(sudo tcpdump -i eth0 -nn not port 22 and not icmp)],
);

# SETTINGS END
################

HOW LOOKS THE USER INTERFACE LIKE

`
+++ CONTROL01 CONTROL_tinyproxy.pl BEGIN +++
 1 [start]
 2 [stop]
 3 [status]
 4 [restart]
 5 [follow]
 6 [dump]
 7 [catService]
 8 [tailf]
 9 [viconfig]
 0 [tcpdump8888]
 a [tcpdumpnot22]

 : [less log]
 . [toggle verbose]
 q [quit] # [license]
+++ CONTROL01 CONTROL_tinyproxy.pl END +++
`

toggle verbose

+++ CONTROL01 CONTROL_tinyproxy.pl BEGIN +++
1 [start] task [sudo systemctl start tinyproxy.service]
2 [stop] task [sudo systemctl stop tinyproxy.service]
3 [status] task [systemctl status tinyproxy.service]
4 [restart] task [sudo systemctl restart tinyproxy.service]
5 [follow] task [journalctl -b -ef -u tinyproxy.service]
6 [dump] task [journalctl -b -e -u tinyproxy.service]
7 [catService] task [systemctl cat tinyproxy.service]
8 [tailf] task [sudo tailf /var/log/tinyproxy/tinyproxy.log]
9 [viconfig] task [sudo vim /etc/tinyproxy/tinyproxy.conf]
0 [tcpdump8888] task [sudo tcpdump -i eth0 port 8888]
a [tcpdumpnot22] task [sudo tcpdump -i eth0 -nn not port 22 and not icmp]

: [less log] logPath [/home/pi/.controlanyapp.d/CONTROL_tinyproxy.pl.log]
. [toggle verbose]
q [quit] # [license]
+++ CONTROL01 CONTROL_tinyproxy.pl END +++