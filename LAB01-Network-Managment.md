This week we installed and configured cross-platform SNMP connectivity for use on the entire network. We installed SNMP services on all our systems and the respective client on nmon01 for running the commands. SNMP was a package for the CentOS 7 systems, and a feature for windows servers installed through roles and features. We also had to configure the firewall for linux allowing its default port of 161. Some issues I had were typos in the Linux configuration files, after reinstalling from issues before. Otherwise, all when smooth with the windows side of the setup, (sometimes I feel like the polar opposite of the entire class). 

***

useful commands:
snmpwalk -Os -c _publickey_ -v2c _hostname_ system
Set-NetFirewallRule -DisplayGroup "_display name_" -Enabled True/False


***

I would love to learn more about the power of SNMP on windows as a GUI tool, and also how it can be used as part of a monitoring application? I see the possibility of the protocol being used and want to explore this.  Additionally, I was wondering if this can be a vulnerability for a device? is there a more secure alternative as the public code was plaintext when capturing traffic. I thought this was a really cool protocol but it lost points with me when I saw how easy it was to intercept. 