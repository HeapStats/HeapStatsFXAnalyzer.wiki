[[New Features of HeapStatsFXAnalyzer]]

==Start HeapStats Analyzer==

===Thread Recorder Pane===

TBD

===JVMLive Pane===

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

2. Access JMX MBean through JConsole
 * JDP packet contains JMX remote address.
 * If JVMLive works on JDK (not JRE), JVMLive will lookup JConsole and will invoke it with JMX remote address.

3. Access/Change configurations/operations at HeapStats 2.0 agent on live.
4. Detect JVM crash on time (OracleJDK only)

==Log Data Pane==

===Resource Data Tab===

Resource Data Tab displays the logs from HeapStats Agent on the specified
range of snapshots.

- Java CPU

  It displays the following information graphically.
  
    user          CPU time spent by the process to execute user-written code
    system        CPU time spent by the process to execute system call

- System CPU

  It displays the following information graphically.
  
    user          CPU time spent on entire system executing user-written code
    nice          CPU time spent on entire system executing user-written code
                   which in low priority
    idle          Idle CPU usage of entire system
    I/O           I/O usage of entire system
    irq           IRQ(Interrupt ReQuest) usage of entire system
    softirq       Software IRQ usage of entire system
    steal         CPU steal usage being used by the virtual machines
    guest         CPU usage being used for virtual guest

- Java Memory

  It displays the following information graphically.
  
    RSS(KB)    The number of pages which are currently being used
    VSZ(KB)    Total size of memory the process occupies in virtual memory

- Threads

  It displays the following information graphically.
  
    threads       The number of threads currently executing in Java application
    monitor       The count of monitor have been executed to avoid race 
                   conditions in Java application
    safepoints    Total count for which application threads were stopped
    safepointtime Total time(msec) for which application threads were stopped

- Process reports

  It displays the following information in table format.

    CPU average       The average CPU usage
    CPU peak          The peak CPU usage
    VSZ average(KB)   The average virtual memory usage
    VSZ peak(KB)      The peak virtual memory usage
    RSS average(KB)   The average physical memory usage
    RSS peak(KB)      The peak physical memory usage


===Log Detail Data Tab===

Log Detail Data Tab displays the information from the fault analysis-related
archive file, which collected and compiled by the HeapStats Agent. The file was 
sorted the oldest dated events on top and latest at the bottom. There is no 
information to display in the view, if the archive file is not collected.
Click the "..." button to display the detail in the textarea. It is able to 
cut, copy and paste text in the textarea.

  It displays the following information in table format.

    FileName        The name of current archive file displayed
    envInfo.txt     JVM environmental information & kernel/libc information 
                    (see *1)
    redhat-release  RedHat distributions information file
                    (The filename is belong to the execution environment)
    cmdline         Process parameter file
    status          Process status file
    smaps           Memory mapping data file
    limits          Process resource limits file
    Socket          Socket endpoint and owner information 
    ThreadDump      Thread dump data(only display deadlock detected by LogTrigger) 
    

  *1 Parameter list of "envInfo.txt" 
    CollectionDate
      - Date of collected information(format: "yyyyMMDD HH:mm:ss")
    LogTrigger
      - Trigger of collected logs(fault occurred/signal caught/deadlock detected)
    VmVersion
      - Version information of virtual machine
    OsRelease
      - OS Release Information
    LibCVersion
      - Version information of libc
    LibCRelease
      - Release Information of libc
    VmName
      - Name of virtual machine
    ClassPath
      - Path of class
    EndorsedPath
      - Endorsed ClassPath
    JavaVersion
      - Version information of Java
    JavaHome
      - Path of JAVA_HOME
    BootClassPath
      - Path of BootClassPath
    VmArgs
      - Startup arguments for virtual machine
    VmFlags
      - Startup flag for virtual machine
    JavaCmd
      - Java Command-line options
    VmTime
      - Startup time of virtual machine(msec)

==Snapshot Tab==

===Summary Data Tab===

Summary Data Tab displays statistical information on the specified range of
snapshots.

If you click the graph region, then a white vertical line appears at the
clicked GC Time. In addition, a white vertical line also appears on the
other graphs(Statistics Chart, Delta Rank LineChart, and Heap Usage
StackedAreaChart) at the same GC Time, and Heap Usage PieChart is redrawn
at the same GC Time.

- Statistics Chart

  It displays the following information graphically.

  - Total Heap Size (KB)
  - New Heap Usage (KB)
  - Old Heap Usage (KB)
  - GC Time (msec)

- Summary

  It displays the following information in table format.

  - SnapShot Count
  - GC Count (Full GC Count (Full), Scavenge GC Count (Young))
  - Minimum GC Time (msec)
  - Maximum GC Time (msec)

===Delta Data Tab===

Delta Data Tab displays the amount of heap memory in use on the specified 
range of snapshots.

- Delta Rank LineChart

  It displays the amount be listed in descending order of the differences 
  between the heap usage per objects for the specified snapshots.

  If "size" is indicated in () of the Chart title, it displays the 
  differences between the heap usage.

  If "instances" is indicated in () of the Chart title, it displays the 
  differences between the total number of instances.

- Heap Usage StackedAreaChart

  It displays cumulated totals of heap usage per objects for the specified
  snapshots.

  The number of objects contains each Top 5 heap usage objects (set by the
  default ranking graph level) and the rest of objects as a group. 

  To change the numbers of objects, you can set up the ranking graph level 
  from the "Option" menu.

  If "size" is indicated in () of the Chart title, it displays the heap 
  memory used in descending order.

  If "instances" is indicated in () of the Chart title, it displays the 
  total number of instances in descending order.

- Object List

  It displays the objects listed in descending order of the differences 
  between the heap memory used by the objects from the Start snapshot to 
  the End snapshot.
  
  To switch "Delta Rank LineChart" and "Heap Usage StackedAreaChart" to 
  display "size" or "instance", you can click the "size" button or the
  "instances" button.

If you click the graph region, then a white vertical line appears at the
clicked GC Time. In addition, a white vertical line also appears on the
other graphs(Statistics Chart, Delta Rank LineChart, and Heap Usage
StackedAreaChart) at the same GC Time, and Heap Usage PieChart is redrawn
at the same GC Time.

===SnapShot Data Tab===

SnapShot Data Tab displays the information of the specified snapshot.
The data for the initial display is provided as the oldest snapshot from 
the source data file. To display a specified snapshot, you can click on 
any snapshot from the "Heap Usage StackedAreaChart" of "Delta Data Tab".

- SnapShot Information

  It displays the following information in the table format.
    
    Date                 Date of the snapshot
    Entries              Total number of the entries
    Total Heap Usage     Total amount of the heap usage
    SnapShot Cause       Cause of snapshot (GC、DataDumpRequest、Interval）
    GC Cause             GC Cause List (see *2)
  
  *2 GC Cause List
    System.gc()
      - GC is explicitly invoked by the Java application.
    FullGCAlot
      - A large number of the Old generation GC (FullGC) occurs.
    ScavengeAlot
      - A large number of the Young generation GC (Scavenge GC) occurs.
    Allocation Profiler
      - GC is explicitly invoked by Allocation Profiler.
    JvmtiEnv ForceGarbageCollection
      - GC is explicitly invoked by JavaTM Virtual Machine Tool Interface 
        (JVM TI).
    No GC
      - No GC occurs.
    Allocation Failure
      - GC is triggered due to the total heap is filled.
    GCLocker Initiated GC
      - GC is triggered when a JNI Critical section is released.
    Heap Inspection Initiated GC
      - GC is invoked by the heap inspection tool.
    Heap Dump Initiated GC
      - GC is triggered by the heap dump.
    Tenured Generation Full
      - Full GC is triggered due to the Old Heap (Old Generation) is filled. 
    Permanent Generation Full
      - Full GC is triggered due to the Perm Heap (Permanent Generation) is 
        filled. 
    CMS Generation Full
       - Full GC is triggered due to the CMS Generation is filled.
    CMS Initial Mark
       - GC required when a concurrent collection cycle is started.
    CMS Final Remark
       - GC required when the concurrent remark phase is finished.
    Old Generation Expanded On Last Scavenge
       - Full GC required when the Old Heap (Old Generation) is expanded 
         on last Scavenge GC.
    Old Generation Too Full To Scavenge
       - Full GC required when the Old Heap (Old Generation) is too full 
         during Scavenge GC.
    Last ditch collection
       - GC required when the system is out of memory.
    ILLEGAL VALUE - last gc cause - ILLEGAL VALUE
       - GC required when an illegal value occurred at the last GC.
    unknown GCCause
       - GC required when an unknown GC cause occurred.
  
- Heap Usage PieChart
  
  It displays the heap usage per objects in a pie chart. The number of 
  objects contains each Top 5 heap usage objects (set by the default 
  ranking graph level) and the rest of objects as a group. 

- Objects List

  It displays all objects are allocated by heap memory when the snapshot 
  is captured.

===Reference Relationship Tab===
Reference Relationship Tab displays the reference relationships from 
the specified object in its parent direction or its child direction.

To display a red ellipsoidal object on this screen, we must select one 
object from the Objects List in DeltaData Tab or in SnapShot Data Tab, 
and double-click it. To expand the reference relationships from the red 
ellipsoidal object or the rectangular objects, we must click them.

We can set up the display preferences about the Reference Relationships 
Tab on this screen.

The following preferences can be set.
- Direction of Reference: It can turn the direction in which referenced 
  from the red ellipse, parent direction or child direction.
- Sort: It can sort the objects in the number of instances order or heap usage order.
- Ranking: It can filter the number of objects which are expanded in a single click.

==Thread Recorder Pane==

==JVMLive Pane==

==Write to CSV==
  
It allows you to export data to CSV in 2 data format as follows.

- Heap Usage
  ALL      - to export the heap usage per class from all snapshots of the 
             source data file
  Selected - to export the heap usage per class from Start snapshot to 
             End snapshot specified by "Select Range"

- GC Statistics
  ALL      - to export the statistical information of the snapshots from 
             all snapshots of the source data file
  Selected - to export the statistical information of the snapshots from 
             the Start snapshot to the End snapshot specified by "Select Range

The following is the example of the column names in each of the fields in 
two data format.

- Heap Usage
  Tag, Name, YYYYMMDD hh:MM:ss_instances, YYYYMMDD hh:MM:ss_total size

- GC Statistics
  SnapShot Date, Full GC Count, Young GC Count, New Heap Usage, Old Heap 
  Usage, Total Heap Size, GC Cause, GC Time


==Filter==

You can limit the number of classes in a view by using a filter option 
from the "Delta Data Tab".

There are two types of filters: "Class Filter" is to remove the specified 
package name of class, "Class Search" is to select the classes.

The filter settings will be in effect at the followings area.

- Delta Data Tab
- SnapShot Data Tab
- Write to CSV

===Class Filter===

Class Filter remove (ignore) the specified package name of the class as follows.

  a) Define the packages and their related classes as a XML file (see *2),
  before you apply a filter.
  
  b) Click the "Add Filter" to select the XML file.
  
  c) Select the XML file and click the "OK" button to load the file. 
  
  d) To filter for specific filter names, use the check box list at 
  "Exclude" row. The list displays all filter names that are defined in 
  the selected XML file.
  
  e) Click the "OK" button to apply the filter settings to take effect.
  
  f) Click the "Clear" button, if you want to disable the filter settings. 
     
  *2 The following is an example of XML file for Class Filter.

 -=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-
  <?xml version="1.0" encoding="UTF-8"?>
  
  <filters>
    <filter name="[FilterName]">    <- define an unique name to display in the Filter Name list.
      <visible>true</visible>       <- true : allow to remove
      <classes>
        <name>java/io/File</name>   <- define the classpath (see *3)
      </classes>
    </filter>
  </filters>
 -=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-
  *3 Class path entries can contain with an asterisk (*) wildcard. 
     The wildcard is available for multiple path entries.

===Class Search===

Class Search selects the classes to limit the view.

  a) Enter the part or the whole of classpath, then a list below the 
  textfield displays the results of the classpath are found from all 
  objects.

  b) Select the classpath form the list. If you want to select more than 
  one classpath, please press with the "shift" or "ctrl" button on your 
  keyboard when you choose the classpath.
  
  c) Click "OK" button to apply the filter settings to take effect.
  
  d) Click the "Clear" button, if you want to disable the filter settings. 
    
==Language==

HeapStats Analyzer supports two languages for display in English or Japanese.
You can specify the following argument in the "heapstats.properties" property.
"en" is set the default language to English. "ja" is set the default language
to Japanese.

  English : language=en
  Japanese: language=ja

==Setting style of Class Path==

You can specify the style of class path to Java type signatures, instead 
of the package names using their fully-qualified-class-name (FQCN).
To set the style of class path to Java type signatures, specify the value 
of the following argument to "true" in the "heapstats.properties" property.

  replace=true

The following table summarizers the encoding for the Java type signatures,
which is the specification of the JNI. 
  
--------------------------------------------------------
  Type Signature                Java Type
--------------------------------------------------------
  B                             byte 
  C                             char 
  I                             int 
  S                             short 
  J                             long 
  D                             double 
  F                             float 
  V                             void
  Z                             boolean 
  L fully-qualified-class;      fully-qualified-class
  [ type                        type[] 
  /                             .
--------------------------------------------------------
See <http://download.oracle.com/javase/6/docs/technotes/guides/jni/spec/types.html#wp16432> for more information.