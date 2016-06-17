Welcome to the spark-tk wiki!


# Getting Started

## "from source code"

To get spark-tk off the ground, we have to establish its dependencies.

#### 1.  The .jars - build them.

From root spark-tk folder, try to build (without running the tests)  

`mvn clean install -DskipTests`

You should see a `core/target/core-1.0-SNAPSHOT.jar` as well as a bunch of jars in `core/target/dependencies`

Now establish the location to the jars

`export SPARKTK_HOME=/full/path/to/spark-tk/core/target`

#### 2.  The python stuff

(If you're only interested in the Scala API, you can skip this one)

The python sparktk library is `spark-tk/python/sparktk`  It has a few dependencies that you may not have.  Look in the `spark-tk/python/requirements.txt` to see what it needs.

Use pip2.7 to install the ones you don't have --except pyspark.  

(And ideally you should use the same py4j that pyspark is using)





