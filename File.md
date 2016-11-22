# File

A little class "file" to load and save .txt files line by line.

```perl
use perluim::file; 

my $file = new perluim::file('robots.txt');
my ($rc,@rows) = $file->load();
if($rc) {
    foreach(@rows) {
        $Console->print("$_");
    }
}

my @Arr = ('s00v09930235','s00v09930236');
$file->save('superwoman.txt',\@Arr);
```

## API

#### load() 

Return all lines in a array. 

---

#### loadString() 

Return all lines as String (usefull if you want to load a SQL Request etc..).

```perl
my $file = new perluim::file('createTable.sql');
my $SQL_Str = $file->loadString(); 

# .. DBI do($SQL_Str) 
```

---

#### save(output: string,array: refArray) 

> Dont forget to escape the array with \

```perl
my @Arr = ('s00v09930235','s00v09930236');
file->save('serversList.txt',\@Arr);
```