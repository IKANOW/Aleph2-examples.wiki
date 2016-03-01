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

Aleph2 provides a simple input format schema (currently: `spooldir` type only), or it is possible to use the full Flume configuration as described below in "Basic Processing".

Any number of the following JSON objects can be inserted into the `input.spool_dirs` array:

```
{
   "enabled": boolean,
   "path": string,
   "test_src_path": string,
   "ignore_pattern": string,
   "delete_on_ingest": boolean,
   "append_basename_field": string,
   "append_path_field": string
}
```

Where (with reference to the [Flume documentation](https://flume.apache.org/FlumeUserGuide.html#spooling-directory-source)):
* `enabled`: if present and set to false, then this input is ignored as if it wasn't present
* `path`: maps to the `spoolDir` parameter in Flume. Note that files in this directory (over which `tomcat` must have write permission) are either renamed or deleted after processing (see `delete_on_ingest`).
* `test_src_path`: if this is specified, then when the "Test" function is invoked on the bucket, the data is copied from here (ie _not_ deleted/renamed) into a transient spooling directory, and the `path` directory is not used.
* `ignore_pattern`: maps to the `ignorePattern` parameter in Flume.
* `delete_on_ingest`: if `true` then the file is deleted when processed, if `false` then it has the string `".COMPLETED"` appended 
   * (note that this only makes sense if the `ignore_pattern` regex pattern will match on files ending `".COMPLETED"`)
* `append_basename_field`: if set then the basename (ie filename minus the path) will be added to the Flume event header map with the specified field name.
* `append_path_field`: if set then the full absolute path will be added to the Flume event header map with the specified field name.

_(The following Flume parameters are fixed: `type=spoolDir`, `channels=mem` (see below), `trackerDir` is set to a unique sub-directory of the `spoolDir`; there's a 'mem' channel with `capacity=1000`, `transactionCapacity=100`, `type=memory`)_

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

