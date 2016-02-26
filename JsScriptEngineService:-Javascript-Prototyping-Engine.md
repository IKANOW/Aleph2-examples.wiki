# Overview

This module enables users to write or upload javascript snippets to perform enrichment, analytics, and business logic as part of batch enrichment or analytics jobs.

Currently it is only possible to access the data using the (performance optimized but occasionally ungainly) hybrid Java/JS API (See below). In the future there will also be a pure JS interface (which will be slightly slower but will enable more standard-looking/portable code).

# Security considerations

Currently the JS prototyping engine is **not** safe for non-admin users on secure clusters. Full JVM based sandboxing and RBAC is on the roadmap, watch this space. In the meantime access to this enrichment engine should be restricted to admin users (by restricting the read rights of the uploaded JAR).

# Configuration

The `batch_enrichment_configs` (or `pipeline_element` in `analytic_threads.jobs.config`) should have the following format:

```
{
  "entry_point": "com.ikanow.aleph2.enrichment.utils.services.JsScriptEngineService",
  "config": { /* object, see below */ },
  "module_name_or_id": "/app/aleph2/library/enrichment_utils.jar",
  "library_names_or_ids": [ /*strings, see below */ ]
}
```

The `config` parameter has the following format:

```
{
   "script": /* string, see below */
   "imports": [ /* strings, see below */ ],
   "config": { /* object, see below */
}
```

Where:
* The `script` field is a Javascript code snippet that is evaluated when the module is loaded (together with the imports, see below)
   * Note that if one of the imports defines the callback function (with a custom name, eg "handle_batch_java_DO_SOMETHING", then the script can be as simple as `var handle_batch_java = handle_batch_java_DO_SOMETHING;`)
* The `imports` is a list of JS files that should be in the classpath, eg in a JAR specified in one of the parent `library_names_or_ids` fields. Each JS file is evaluated (before the `script` script) when the module is loaded.
* The `config` object is an arbitrary JSON object that is available to the script via the `_a2.config` variable (see below)

# Script API

* ```function handle_batch_java(json_stream, len, grouping_key)```

   * This method must be implemented by the user (either in the script or one of the imports), and is called for each batch of objects, with the following parameters:
      * `json_stream` - is a (java) stream of (java) `JsonNode` (in fact `ObjectNode`s) - use `.toArray()` or `.toIterator()` to convert to an array or (JSON) iterator
         * (An expensive but easy way to convert to a stream of JS objects would be `json_stream.map(function(m) JSON.parse(m.toString()))`)
      * `len` - may be null (if the size of the stream is unknown - this is typically the case when `grouping_key` is non-null), else is the size of `json_stream`
      * `grouping_key` - if this module comes immediately after a grouping stage, this is a JSON object (represented by a (java) `JsonNode`) that defines which group this is (eg reduce key in a simple map/reduce architecture)/

   * To promote any object (whether received/mutated/created) to the next stage of the enrichment pipeline (or output it if this is the final stage), simply call

      * `_a2.emit(json_to_promote)`

      * Where `json_to_promote` can be any of:
         * JS or Java string, in which case it is serialized in JSON (will error if not valid JSON)
         * Java `ObjectNode`, in which case it is sent (this is the fastest)
         * JS object, in which case it is converted into a Java `ObjectNode` (this is the slowest)
         * The return value is a java `Validation<BasicMessageBean, JsonNode>` meaning that on failure (`return_value.isFail()`), the error message can be accessed via `return_value.fail().message()`.

   * Similarly, the method

      *`_a2.externalEmit(bucket_full_name, json_to_promote)` will emit the specified JSON object into the input of the specified bucket (defined by its `full_name` field).
         * Note that the `bucket_full_name` referenced above should be in the bucket's root `external_emit_paths` list of paths/globs
         * The return value is a java `Validation<BasicMessageBean, JsonNode>` meaning that on failure (`return_value.isFail()`), the error message can be accessed via `return_value.fail().message()`.       

TODO more details

# Test harness

In order to make it easier to debug JS scripts, write production level unit-tested code, etc. There is a (currently very basic) Java-based test harness available

TODO

