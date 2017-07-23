Welcome to the ris wiki!
This ris is for installing stable ruby language versions.

1. Execute setup.
oyj@oyj-X555QG:~/ris-master$ ./setup 
################################################################################
#                    Ruby installer for testing many rubies                    #
#                                                                              #
#  This Script is for installing rubies(http://www.ruby-lang.org/) from source.#
#  Requirements                                                                #
#                                                                              #
#  1) sudo to get root privilegement to install pre-required package for       #
#     compiling ruby from sources.                                             #
#  2) Linux distro(Centos, or Ubuntu).                                         #
#  3) Bash shell(GNU bash, version 4.1.2(2)-release (x86_64-redhat-linux-gnu)) #
#  4) Tested under Centos6.8 and Ubuntu server(xenial)-vagrant dev env         #
#                                                                              #
#                                                                              #
#                              Written by Oh Young Jooung (wnapdlf05@gmail.com)#
################################################################################
 Installing pre requirement packages for compiling ruby 
 Are you going to update your whole repo(apt)?,Default:No 
#Omitted.
##### Available .xz extension ruby versions ##### 
0) 	 ruby-2.1.3.tar.xz
1) 	 ruby-2.1.4.tar.xz
2) 	 ruby-2.1.5.tar.xz
3) 	 ruby-2.1.6.tar.xz
4) 	 ruby-2.1.7.tar.xz
5) 	 ruby-2.1.8.tar.xz
6) 	 ruby-2.1.9.tar.xz
7) 	 ruby-2.2.0.tar.xz
8) 	 ruby-2.2.1.tar.xz
9) 	 ruby-2.2.2.tar.xz
10) 	 ruby-2.2.3.tar.xz
11) 	 ruby-2.2.4.tar.xz
12) 	 ruby-2.2.5.tar.xz
13) 	 ruby-2.2.6.tar.xz
14) 	 ruby-2.2.7.tar.xz
15) 	 ruby-2.3.0.tar.xz
16) 	 ruby-2.3.1.tar.xz
17) 	 ruby-2.3.2.tar.xz
18) 	 ruby-2.3.3.tar.xz
19) 	 ruby-2.3.4.tar.xz
20) 	 ruby-2.4.0.tar.xz
21) 	 ruby-2.4.1.tar.xz 	 Most stable!
 Please choose the ruby version from 0) to 21)  
20
Omitted...
making dummy probes.h
compiling main.c
compiling dmydln.c
compiling miniinit.c
compiling dmyext.c
compiling miniprelude.c
compiling array.c
compiling bignum.c

...Omitted...
installing default gems:      /home/oyj/.rubies/ruby-2.4.0/lib/ruby/gems/2.4.0 (build_info, cache, doc, extensions, gems, specifications)
                              bigdecimal 1.3.0
                              io-console 0.4.6
                              json 2.0.2
                              openssl 2.0.2
                              psych 2.2.2
                              rdoc 5.0.0
installing bundle gems:       /home/oyj/.rubies/ruby-2.4.0/lib/ruby/gems/2.4.0 (build_info, cache, doc, extensions, gems, specifications)
                              did_you_mean 1.1.0
                              xmlrpc 0.2.1
                              test-unit 3.2.3
                              power_assert 0.4.1
                              net-telnet 0.1.1
                              rake 12.0.0
                              minitest 5.10.1
New gem is /home/oyj/.rubies/ruby-2.4.0/bin/gem
New irb is /home/oyj/.rubies/ruby-2.4.0/bin/irb
Successful of adding completion function into irb file

#
oyj@oyj-X555QG:~/ris-master$ ruby -v
ruby 2.4.0p0 (2016-12-24 revision 57164) [x86_64-linux]
oyj@oyj-X555QG:~/ris-master$ 

Simple and convenient. 




