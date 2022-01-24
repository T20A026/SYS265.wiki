This week we rebuild a modified version of the environment we worked with is sys 255. This new environment uses a windows core-based AD server and management server which I like much more than the one-stop-shop approach last semester. My memory was jogged in the use of certain PowerShell formatting like used in the last deliverable (not counting the Tech journal) and also the creation and location of PTR records for reverse lookup. I am much happier with the networks naming scheme these far as last semester that came back to bite me. The lab was pretty straight forward and everything when smoothly when the deliverables came around. I spent the most time figuring out how to enumerate the PTR Records. 

***

Command for finding PTR's remotely: GetDnsServerResourceRecord -ComputerName _InsertDNSServer_
 -ZoneName _networkaddress_.inaddr.arpa -RRType _recordtype_


***

I Would like to learn more about Powershell command structuring
I would like to learn more about legacy/differences in older windows server editions that we will run into in the workplace
I would like to learn more about managing windows servers remotely from Linux if possible?