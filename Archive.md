# Archive 

Archive use automated_deployment_engine. This class is not compatible for Distsrv probe.

## API

#### getPackages(name?: string,version?: string): (NIMRC,array)

Get all archive packages from a hub.

```perl 
my ($RC,@Packages) = hub->getArchivePackages();
if($RC == NIME_OK) {
    # ...
}
```

#### ade_addPackageSyncRule(pkg: package): NIMRC 

Add synchronisation rule to the ADE.

```perl
my $RC = hub->ade_addPackageSyncRule(pkg);
if($RC == NIME_OK) {
    # ...
}
```

#### deletePackage(pkg: package) : NIMRC

Delete a package from archive.

```perl
my $rc = hub->deletePackage('name','version');
if($RC == NIME_OK) {
    # ...
}
```