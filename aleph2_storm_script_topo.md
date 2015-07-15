# How to use aleph2_storm_script_topo

### JavaScriptTopology

This is an example of using the  **JavaScriptBolt** to do some custom string processing in javascript. An  IP-number is split into network and subnet part. The script functions check() and splitI{ are used to process the data.

### JavaScriptTopology2
This is a more elaborate example of using a more generic **JavaScriptMapperBolt** and **JavaScriptFolderBolt**.
The topoology also uses a **TimerSpout**, additionally to the **TopologyEntryPoinSpout** in order to enable periodic processing of IP number/subnet occurences.

![JavaScriptTopology2](https://github.com/IKANOW/Aleph2-examples/blob/master/aleph2_storm_script_topo/model/topology2.png)



