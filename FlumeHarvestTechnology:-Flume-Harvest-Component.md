# Overview

The Flume Harvester enables users to configure the high-performance, mature, and widely-used [Flume](https://flume.apache.org/FlumeUserGuide.html) infrastructure to bring data into Aleph2, either via its standard batch (HDFS) and streaming (Kafka) end-points, or (more as a debug capability) directly into any of its data stores.

# Security considerations

Currently the Flume harvesters is **not** safe for non-admin users on secure clusters. It will shortly be integrated with RBAC but in the meantime access to this enrichment engine should be restricted to admin users (by restricting the read rights of the uploaded JAR).

# Bucket configuration

Because of its flexibility, Flume has a reasonably complicated per-bucket configuration model. At the top level it looks like this:

```
```

TODO more details

# Global configuration

In most cases it will not be necessary to apply global configuration, but the following fields are configurable per shared library (TODO):

```
{
   "flume_config_path": string, // defaults to "/etc/flume/conf"
   "flume_service_path": string // defaults to "/usr/hdp/current/flume-server/bin/flume-ng"
}
```

Where:
* `flume_config_path`: 
* `flume_service_path`: 

