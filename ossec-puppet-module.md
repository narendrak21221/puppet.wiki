class ossec {
exec { 'update':
command => 'apt-get update -y',
path    => '/usr/bin'
} ->

#package { 'build-essential': ensure => installed } ->
package { 'inotify-tools': ensure => installed } ->
#package { 'ntp': ensure => installed } ->
#service { 'ntp': ensure => running } ->

exec { 'tar.gz': command => 'wget -U ossec -O /tmp/ossec-hids-2.8.1.tar.gz http://www.ossec.net/files/ossec-hids-2.8.1.tar.gz', path => '/usr/bin' } ->

exec { 'checksum': command => 'wget -U ossec -O /tmp/ossec-hids-2.8.1-checksum.txt http://www.ossec.net/files/ossec-hids-2.8.1-checksum.txt',
path => '/usr/bin' } ->

exec { 'mkd5': command => 'md5sum -c /tmp/ossec-hids-2.8.1-checksum.txt', cwd => '/tmp', path => '/usr/bin' } ->
exec { 'sha1': command => 'sha1sum -c /tmp/ossec-hids-2.8.1-checksum.txt', cwd => '/tmp', path => '/usr/bin' } ->
exec { 'untar_ossec': command => 'tar -xf /tmp/ossec-hids-2.8.1.tar.gz', cwd => '/tmp', path => '/bin' } ->

file_line { 'installation':
        path => '/tmp/ossec-hids-2.8.1/etc/preloaded-vars.conf',
        line => 'USER_NO_STOP="y"
USER_LANGUAGE="en"
USER_INSTALL_TYPE="local"
USER_DIR="/var/ossec"
USER_DELETE_DIR="y"
USER_ENABLE_ACTIVE_RESPONSE="y"
USER_ENABLE_SYSCHECK="y"
USER_ENABLE_ROOTCHECK="y"
USER_UPDATE="y"
USER_UPDATE_RULES="y"
USER_BINARYINSTALL="y"
USER_ENABLE_EMAIL="n"
USER_ENABLE_SYSLOG="y"
USER_ENABLE_FIREWALL_RESPONSE="y"
USER_ENABLE_PF="y"
USER_PF_TABLE="ossec_fwtable"
USER_WHITE_LIST="192.168.2.1 192.168.1.0/24"',
} ->
exec { 'install_make': command => 'make all', cwd => '/tmp/ossec-hids-2.8.1/src', user => 'root', } ->
#=======
#>>>>>>> stable201602
#exec { 'install': command => '/tmp/ossec-hids-2.8.1/install.sh', cwd => '/tmp/ossec-hids-2.8.1', user => 'root', } ->
exec { 'install': command => '/tmp/ossec-hids-2.8.1/install.sh', cwd => '/tmp/ossec-hids-2.8.1', user => 'root', } ->
#{
#{
#$a = ['[monitor:///var/ossec/logs/alerts/alerts.log]','[monitor:///var/ossec/logs/active-response.log]','[monitor:///var/ossec/logs/ossec.log]']
#disabled=0',
#file_line { 'ossec_splunk':
 #path => '/opt/ splunkforwarder/etc/system/local/inputs.conf'',
 #line => $a,
#}
#} ->
#{
#{
file_line { 'ossec_splunk':
        path => '/opt/splunkforwarder/etc/system/local/inputs.conf',
        line => '[monitor:///var/ossec/logs/alerts/alerts.log]

disabled = 0',
        #path => '/opt/splunkforwarder/etc/system/local/inputs.conf',
        #line => '[monitor:///var/ossec/logs/active-response.log]
#disabled = 0',
        #path => '/opt/splunkforwarder/etc/system/local/inputs.conf',
        #line => '[monitor:///var/ossec/logs/ossec.log]
#disabled = 0',
} ->
#} ->
exec { 'start-ossec': command => '/var/ossec/bin/ossec-control start', cwd => '/var/ossec/bin/', user => 'root', }

}

