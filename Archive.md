# Archive 

Archive use automated_deployment_engine default callbacks. This class is now compatible with distsrv if you configure `cb_support` is set to "distsrv"

Retrieve archive from hub class.

```perl
my $archive = hub->archive();
$archive->{cb_support} = "distsrv" # Configure for distsrv !
```

## Variables 

| Name | Type |
| --- | --- |
| hub | hub |
| cleanAddr | string |
| cb_support | ade or distsrv |
| robotname | string |
| probePort | number |

##### How to use variables

```perl
$Console->print($archive->{variableName});
```

## API

### (local_)getPackages(name?: string,version?: string,distsrv?: boolean)
> Return NIMRC,Array of package

Get all archive packages from a hub.

```perl 
my ($RC,@Packages) = archive->getPackages();
if($RC == NIME_OK) {
    # ...
}
```

---

### (local_)ade_addPackageSyncRule(pkg: package)
> Return NIMRC

Add synchronisation rule to the ADE.

```perl
my $RC = $archive->ade_addPackageSyncRule(pkg);
if($RC == NIME_OK) {
    # ...
}
```

---

### (local_)deletePackage(pkg: package)
> Return NIMRC

Delete a package from archive.

```perl
my $RC = $archive->deletePackage(pkg);
if($RC == NIME_OK) {
    # ...
}
```