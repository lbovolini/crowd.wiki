# How to run examples

1. clone repo 
```sh
git clone https://github.com/lbovolini/crowd
```
2. build modules 
```sh
mvn clean package
```
3. build examples
```sh
cd examples
mvn clean package
```
4. go to crowd output dir
```sh
cd ~/crowd
```

## without remote class/native library loading

1. copy application classes `crowd-example-hello-0.0.1-SNAPSHOT.jar` from hello example target dir `crowd/examples/hello/com.github.lbovolini.crowd.example.hello/target` to crowd ouput dir

2. open a new terminal and run server <br> where \`pwd` it's crowd output dir absolute path
```sh
java -Dport=8006 -Dcodebase.root=`pwd` -jar crowd-example-hello-master-0.0.1-SNAPSHOT-jar-with-dependencies.jar
```

3. open a new terminal and run client

```sh
java -jar crowd-client-0.0.1-SNAPSHOT-jar-with-dependencies.jar

```

## with remote class/native library loading
TODO