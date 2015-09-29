[[New Features of HeapStatsFXAnalyzer]]

==Start HeapStats Analyzer==

===Thread Recorder Pane===

TBD

===JVMLive Pane===

  a) You should open port(s) at firewall on your OS.

* JDP
 * Multicast address: -Dcom.sun.management.jdp.address : default value is 224.0.23.178
 * Port number: -Dcom.sun.management.jdp.port : default value is 7095
* Error report server
 * Port number: -Derrorreport.server.port : default value is 4711

  b) Select JVMLive tab.


==Thread Recorder Pane==

TBD


==JVMLive Pane==

JVMLive provides four features:

1. Lookup JVMs through JDP (Java Discovery Protocol)
 * JVMLive catches JDP multicast packets. If java processes which are set JDP appear on network, JVMLive lists them to "JVM list" view.
 * If you want to active JDP, you have to add Java options as below:
```
-Dcom.sun.management.jmxremote.port=<JMX port>
-Dcom.sun.management.jmxremote.authenticate=<true|false>
-Dcom.sun.management.jmxremote.ssl=<true|false>
-Dcom.sun.management.jmxremote.autodiscovery=true
```
 * JDP packet will be sent at regular intervals. If JDP packet is stopped, color of process in JVM list view changes to orange.

2. Access JMX MBean through JConsole
 * Click process in JVM list view, then details will be shown at right table view.
 * Click JMX remote address.
  * If JVMLive works on JDK (not JRE), JVMLive will lookup JConsole and will invoke it with JMX remote address.

3. Access/Change configurations/operations at HeapStats 2.0 agent on live.
 * Click process in JVM list view.
 * Click HeapStats version string.

4. Detect JVM crash on time (OracleJDK only)
