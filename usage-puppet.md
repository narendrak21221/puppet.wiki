https://docs.puppet.com/puppet/latest/lang_node_definitions.html#syntax -->node definition if you want to specify some information for different servers only 

# /etc/puppetlabs/puppet/manifests/site.pp
node 'www1.example.com' {
  include common
  include apache
  include squid
}
node 'db1.example.com' {
  include common
  include mysql
}



*******git branching(git branching are puppet environments)
https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging

git merge branch to master

****https://docs.puppet.com/puppet/latest/type.html#exec-attributes----> users,group,services,cron,package,exec mostly used

https://docs.puppet.com/puppet/latest/lang_conditional.html---> if and else for writing conditions like if 


if $facts['is_virtual'] {
  warning('Tried to include class ntp on virtual machine; this node may be misclassified.')
}
elsif $facts['os']['family'] == 'Darwin' {
  warning('This NTP module does not yet work on our Mac laptops.')
}
else {
  include ntp
}
An “unless” statement:

unless $facts['memory']['system']['totalbytes'] > 1073741824 {
  $maxclient = 500
}
A case statement:

case $facts['os']['name'] {
  'Solaris':           { include role::solaris }
  'RedHat', 'CentOS':  { include role::redhat  }
  /^(Debian|Ubuntu)$/: { include role::debian  }
  default:             { include role::generic }
}
A selector:

$rootgroup = $facts['os']['family'] ? {
  'Solaris'          => 'wheel',
  /(Darwin|FreeBSD)/ => 'wheel',
  default            => 'root',
}

file { '/etc/passwd':
  ensure => file,
  owner  => 'root',
  group  => $rootgroup,
}


https://puppet.com/blog/git-workflows-puppet-and-r10k --->deploying 

https://puppet.com/blog/git-workflow-and-puppet-environments----> git workflow for puppet.

% git branch
* production
% git checkout -b new_feature
Switched to a new branch 'new_feature'
% mvim site.pp
% git add site.pp
% git commit -m 'Implemented my feature'
[new_feature 25a9e1b] Implemented my feature
 1 files changed, 1 insertions(+), 0 deletions(-)
% git push origin new_feature
Counting objects: 5, done.
Writing objects: 100% (3/3), 255 bytes, done.
Total 3 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (3/3), done.
remote: Creating new environment new_feature
To git@git.host:deploy.git
 * [new branch]      new_feature -> new_feature
And from here on out, you can use the new_feature environment on your hosts, and use git like you would with any code base.


**search for puppet branches environment in Google.

*****************https://docs.puppet.com/facter/latest/core_facts.html#operatingsystem ----->>>> PUPPET FACTS


**$$$$$ https://forge.puppet.com/puppetlabs/stdlib ----->>> config tool
https://github.com/puppetlabs/puppetlabs-stdlib



https://docs.puppet.com/guides/augeas.html *******

Example:

For example, the “PermitRootLogin” setting in sshd_config can be referenced like this:

$ augtool print /files/etc/ssh/sshd_config/PermitRootLogin
/files/etc/ssh/sshd_config/PermitRootLogin = "yes"
And it can be modified:

$ augtool
augtool> set /files/etc/ssh/sshd_config/PermitRootLogin no
augtool> save
Saved 1 file(s)
$ grep PermitRootLogin /etc/ssh/sshd_config
PermitRootLogin no



*********https://docs.puppet.com/puppet/3.7/  



