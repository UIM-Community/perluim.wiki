# Roadmap

This page is dedicated for all possible features that can be implemented into the framework.

## Release 4 ( Long term support )

For release 4 we focus on minor enhancement and bug fixes only.

#### R4.3
- Implement a new class to manage CFG with the C Way API.
- New class to manage script arguments (@ARGV). 
- Add missing callbacks in probe.pm
- Add job_remove to archive.pm (distsrv callback)
- Fix bad addr in probe.pm default property.
- setKey to support optional key and value (useful for deleting a section).
- Add an auto-loader to main.pm

#### R4.4+
- Add prototype of new Request object to replace nimRequest and nimNamedRequest 
- Better constant log mechanism ( with save of current execution in a specific path )
- Evol alarms.pm to support NAS callbacks.
- Add filemap params as properties of filemap class ( `$map->{sub}->{var}` )

#### Documentation
- Add a graphic map of all methods (cool for new users / developers). 

## Release 5 ( Draft ) 

> R5 is actually in draft. I'm training my self on perl advanced practices to bring a new powerfull release.

Found a Preview [Here](https://github.com/fraxken/perluim/wiki/Perluim-5-Preview)

- Continue or remove threadspool class.
- Bring a better support for local methods (less code, better loadup perf, better API). 
- Draft a server class (find a way to attach method to a blessed ref). 
- Add events emitter to each class for debugging purpose and better call handling. 
- Draft alarmsmanager V2 ( Better regex parsing & native alarm triggering with spooler ). -> Drop Perl SDK support.
- Find better name for filemap and filereader class. 
- Draft ump.pm V2 (with better multi-ump support & HTTP call support). 
- Create a dep package with XML::Simple, HTTP and event emitter.