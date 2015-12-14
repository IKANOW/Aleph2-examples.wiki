# Overview

The Flume Harvester enables users to configure the high-performance, mature, and widely-used [Flume](https://flume.apache.org/FlumeUserGuide.html) infrastructure to bring data into Aleph2, either via its standard batch (HDFS) and streaming (Kafka) end-points, or (more as a debug capability) directly into any of its data stores.

# Security considerations

Currently the Flume harvesters is **not** safe for non-admin users on secure clusters. It will shortly be integrated with RBAC but in the meantime access to this enrichment engine should be restricted to admin users (by restricting the read rights of the uploaded JAR).

# Bucket configuration

Because of its flexibility, Flume has a reasonably complicated per-bucket configuration model. At the top level it looks like this:

```
{
   // (INPUT)
   "input": {  
      "spool_dirs": [
         { /* see below */ }   
      ]
   },

   // (BASIC PROCESSING)
   "flume_config": { /* see below */ },
   "flume_config_str": string,
   "flume_config_test_overrides": { /* see below */ },
   "substitution_prefix": string,

   // (ADVANCED PROCESSING)
   "morphlines_config": { /* see below */ },
   "morphlines_config_str": string,

   // OUTPUT
   "output": {
      "add_time_with_name" string,   

      // one of:
      "json": { /* see below */ },
      "csv": { /* see below */ }

      // (more for debugging)
      "direct_output": [ string ],
      "batch_schema": { /* see below */ }
   }
}
```

### Input

TODO

### Basic processing

TODO

### Advanced processing

TODO

### Output

TODO 

# Global configuration

In most cases it will not be necessary to apply global configuration, but the following fields are configurable per shared library (TODO):

```
{
   "flume_config_path": string, // defaults to "/etc/flume/conf"
   "flume_service_path": string // defaults to "/usr/hdp/current/flume-server/bin/flume-ng"
}
```

Where:
* `flume_config_path`: the path on the system whether the Flume default configuration is stored
* `flume_service_path`: the path on the system where the binary (`"flume-ng") resides

