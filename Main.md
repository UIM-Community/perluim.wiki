# Main 

# API

#### setLog(log)

#### setAuthentification(login: string,password: string)

#### HTTP(method: string,url: string) 

#### getLocalRobot() 

#### getAllRobots() 

```perl
my @Robots = main->getAllRobots();
```

#### getLocalHub()

#### getArrayHubs()

#### getHashHubs() 

#### createDirectory(path: string) 

```perl
main->createDirectory('ouput/test');
```

#### getDate() 

Return a date like this `20161121_181718`

#### getHashRobots(hubname: string,hubserver: string)

#### getArrayRobots(hubname: string,hubserver: string)

#### getLocalArrayRobots(retry: number)

#### doSleep(nTime: number)

Sleep the script for 'nTime'.