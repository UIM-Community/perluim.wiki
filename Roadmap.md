# Roadmap

This page is dedicated for all possible features that can be implemented into the framework for the LTS release or the current release.

## Release 4 ( Long term support )

- Finalize the documentation for the release 4.2 
- Add a graphic map of all methods (cool for new users / developers). 
- Refactor log constructor ( not very clear ) for the release 4.2. 
- Create a perluim package for Nimsoft.

## Release 5 ( Draft ) 

> R5 is actually in draft. I'm training my self on perl advanced practices to bring a new powerfull release.

- Continue or remove threadspool class.
- Bring a better support for local methods (less code, better loadup perf, better API). 
- Draft a server class (find a way to attach method to a blessed ref). 
- Add events emitter to each class for debugging purpose and better call handling. 
- Draft alarmsmanager V2 ( Better regex parsing & native alarm triggering with spooler ). -> Drop Perl SDK support.
- Find better name for filemap and filereader class. 
- Draft ump.pm V2 (with better multi-ump support & HTTP call support). 
- Add a subfolder for read-only class ( adejob, dtsrvjob, tunnels, queue ) 
- Evol alarms.pm for to support NAS callbacks.
- Move cleanDirectory from log.pm to utils.pm 
- Draft log.pm V2 ( Like JAVA SDK, link logger to each class or Object easily ). 
- Create a dep package with XML::Simple && HTTP libs.