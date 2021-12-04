# How to Run it?

1. You will need to install Java on the host;
2. Run `mvn clean package -Dmaven.test.skip=true` under the root directory of the repository;
3. To run the benchmark against TickTock,

> *    cd opentsdb/target/opentsdb-0.0.1
> *    cp ../../config.properties.ticktock conf/config.properties

4. Update `conf/config.properties`; Specifically, update `HOST`, `PORT`
5. Run `benchmark.sh`
