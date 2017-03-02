# Filemap

Filemap has been created to bring features that permit to the developer to create and manage temporary data on the Disk directly with the Perl SDK cfg API.

Exemple to manage alarms clear.

```perl
my $int_identifier = "selfmon_int_$robot->{name}";
if($robot->{status} == 1) {
    # Generate new alarm here
    if($rc_alarm == NIME_OK) {
        my %Args = (
            suppkey => "$int_identifier"
        );
        $filemap->set("$int_identifier",\%Args); # if ok : add new entry in filemap.
    }
}
elsif($filemap->has("$int_identifier")) {
    # Generate alarm clear here!
    if($rc_alarm == NIME_OK) {
        $filemap->delete("$int_identifier"); # if ok : delete entry in filemap.
    }
}
```

**Warning:** This is not a complete exemple.

## Constructor 

```perl
use perluim::filemap; 

my $map = new perluim::filemap("temp.cfg");
# DO Action here!
$map->set("hello",{});
# DO Action here!
$map->writeToDisk();
```

## API

### has(key: string)
> Return boolean (1 or 0)

```perl
$filemap->has('key'); # same as has('/key')
```
---

### delete(key: string)

```perl
$filemap->delete('key');
```
---

### set(key: string,params: hashRef)

```perl
my %Args = (
    text => "hello world"
);
$filemap->set('hello',\%Args);
```

---

### getParams(key: string)

```perl
my %Hash = $filemap->getParams('hello');
```

---

### writeToDisk()

Save all changes to the disk. (Call it at the end of your script).

```perl
$filemap->writeToDisk();
```