# Overview

This module enables users to write or upload javascript snippets to perform enrichment, analytics, and business logic as part of batch enrichment or analytics jobs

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
* The `imports` is a list of JS files that should be in the classpath, eg in a JAR specified in one of the parent `library_names_or_ids` fields. Each JS file is evaluated (before the `script` script) when the module is loaded.
* The `config` object is an arbitrary JSON object that is available to the script via the `_a2.config` variable (see below)

# Script API

```function handle_batch_java(json_stream, len, grouping_key)```

TODO

# Reminder: building and editing scripts in the V1 Source Editor

TODO

