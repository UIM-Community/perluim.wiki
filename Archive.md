# Archive 

Archive use automated_deployment_engine default callbacks. This class is now compatible with distsrv if you configure `cb_support` is set to "distsrv"

Retrieve archive from hub class.

```perl
my $archive = hub->archive();
$archive->{cb_support} = "distsrv" # Configure for distsrv !
```

## API

#### getPackages(name?: string,version?: string,distsrv?: boolean): (NIMRC,array)

Get all archive packages from a hub.

```perl 
my ($RC,@Packages) = archive->getPackages();
if($RC == NIME_OK) {
    # ...
}
```

#### ade_addPackageSyncRule(pkg: package): NIMRC 

Add synchronisation rule to the ADE.

```perl
my $RC = archive->ade_addPackageSyncRule(pkg);
if($RC == NIME_OK) {
    # ...
}
```

#### deletePackage(pkg: package) : NIMRC

Delete a package from archive.

```perl
my $rc = archive->deletePackage(pkg);
if($RC == NIME_OK) {
    # ...
}
```