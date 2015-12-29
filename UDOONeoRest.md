## Introduction

See the [udooneorest](https://github.com/marksull/udooneorest) page

### REST calls

Exporting a GPIO, setting the direction and setting a value.
```
curl -v -H 'Content-Length: 0' -X PUT http://localhost:4567/gpio/102/export
curl -v -H 'Content-Length: 0' -X POST http://localhost:4567/gpio/102/direction/out
curl -v -H 'Content-Length: 0' -X PUT http://localhost:4567/gpio/102/value/1
curl -v -H 'Content-Length: 0' -X PUT http://localhost:4567/gpio/102/value/0
```                  

Read operations

```
curl -v http://localhost:4567/gpio/102/direction
curl -v http://localhost:4567/gpio/102/value
```                  


Performing an invalid call
```
curl -v -H 'Content-Length: 0' -X PUT http://localhost:8085/udooneorest/invalid_call
```

Error returned When the gpio hasn't been exported yet
```
{"status" : "failed", "message" : "No such file or directory @ rb_sysopen - /sys/class/gpio/gpio142/value"}
```

When the gpio direction isn't set to out
```
{"status" : "failed", "message" : "Operation not permitted error occurred. Has the gpio been set to output mode?"}
```


### lazyrest
As an alternative to the REST cals above

```
curl -v http://localhost:4567/lazyrest/gpio/25/export
curl -v http://localhost:4567/lazyrest/gpio/25/direction/out
curl -v http://localhost:4567/lazyrest/gpio/25/value/1


curl -v http://localhost:4567/lazyrest/gpio/105/export
curl -v http://localhost:4567/lazyrest/gpio/105/direction/out
curl -v http://localhost:4567/lazyrest/gpio/105/value/1


curl -v http://localhost:4567/lazyrest/gpio/104/export
curl -v http://localhost:4567/lazyrest/gpio/104/direction/out
curl -v http://localhost:4567/lazyrest/gpio/104/value/1

curl -v http://localhost:4567/lazyrest/gpio/142/export
curl -v http://localhost:4567/lazyrest/gpio/142/direction/out
curl -v http://localhost:4567/lazyrest/gpio/142/value/1

curl -v http://localhost:4567/lazyrest/gpio/143/export
curl -v http://localhost:4567/lazyrest/gpio/143/direction/out
curl -v http://localhost:4567/lazyrest/gpio/143/value/1
```


### checking versions

- To get versions of gems: ```gem list```
- To find if anything needs updating: ```gem outdated```
- To update all: ```gem update```
- To update this gem: ```gem update udooneorest```





