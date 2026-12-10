# Context Engine

You can use the Context Engine API to [read collected device context](#getting-context-data) and [receive updates](#monitoring-context-updates) when a value changes. A *provider* collects context, and a *data key* identifies what it collects. Each context item includes the key, its value, and the time the provider collected it.

## Prerequisites

The Context Engine API is available since Tizen 10.1. Declare the base privilege in `tizen-manifest.xml`:

```xml
<privileges>
    <privilege>http://tizen.org/privilege/context</privilege>
</privileges>
```

Include `<context_engine.h>` to use the Context Engine API. The examples also include `<dlog.h>` to log errors with `dlog_print()`.

```c
#include <context_engine.h>
#include <dlog.h>

#define CONTEXT_LOG_TAG "ContextEngineGuide"
```

## Connecting to the Context Engine

Use asynchronous initialization with `context_engine_initialize()` to keep the application main loop responsive and receive connection state changes. A successful return means that the connection attempt has started. Wait until the callback receives `true` before reading context or registering for updates. A value of `false` means the connection was lost.

Call `start_engine()` during application startup. Replace the example provider and key with names registered on the target device. For this example, choose a key that supports notifications and is shared across profiles.

```c
static context_engine_h engine;
static const char *provider = "example-provider";
static const char *keys[] = {"example-key"};
static bool connected;
static bool subscribed;

static int read_context(void);
static int monitor_context(void);

static void
on_connection_changed(bool is_connected, void *user_data)
{
    connected = is_connected;
    if (!connected) {
        subscribed = false;
        return;
    }

    int ret = read_context();
    if (ret != CONTEXT_ENGINE_ERROR_NONE)
        dlog_print(DLOG_ERROR, CONTEXT_LOG_TAG, "Context lookup failed (%d)", ret);

    ret = monitor_context();
    subscribed = (ret == CONTEXT_ENGINE_ERROR_NONE);
    if (!subscribed)
        dlog_print(DLOG_ERROR, CONTEXT_LOG_TAG, "Context subscription failed (%d)", ret);
}

static int
start_engine(void)
{
    return context_engine_initialize(&engine, on_connection_changed, NULL);
}
```

For a worker thread that can block until the connection is ready, `context_engine_initialize_sync()` is also available. It does not register a connection state callback.

## Getting Context Data

Set the provider and keys on a request. The provider declares the personally identifiable information (PII) level of its data. Add the appropriate privilege to the manifest alongside the base privilege:

| Data to read | Additional privilege |
| --- | --- |
| Level 1 | None |
| Level 2 | `http://tizen.org/privilege/context.data.sensitive` (also covered by `context.data.critical`) |
| Level 3 | `http://tizen.org/privilege/context.data.critical` |

Where privacy management is supported and enabled, obtain user consent for the additional privilege through the Privacy Privilege Manager (PPM) API before reading the data. Individual keys and providers can impose additional access requirements.

Read each returned item inside the iteration callback. The timestamp is in milliseconds since the Unix epoch. The response owns the item and its strings. Copy any strings your application needs after destroying the response.

```c
static void
read_item(context_engine_context_h item)
{
    const char *key, *value;
    long long timestamp_ms;

    if (context_engine_context_get_key(item, &key) == CONTEXT_ENGINE_ERROR_NONE &&
        context_engine_context_get_value(item, &value) == CONTEXT_ENGINE_ERROR_NONE &&
        context_engine_context_get_timestamp(item, &timestamp_ms) == CONTEXT_ENGINE_ERROR_NONE) {
        /* Use key, value, and timestamp_ms to update the application view. */
    }
}

static bool
on_item(context_engine_context_h item, void *user_data)
{
    read_item(item);
    return true;  /* Continue to the next item. */
}

static bool
on_key_failure(const char *key, context_engine_error_e error,
               const char *message, void *user_data)
{
    dlog_print(DLOG_ERROR, CONTEXT_LOG_TAG, "Context key %s failed (%d): %s", key, error, message);
    return true;
}
```

Call `context_engine_get_context()` and check both its return value and the response. A successful lookup can include failures for individual keys. An unsuccessful lookup can also return a response with failure details. Destroy every response you receive.

```c
static int
read_context(void)
{
    context_engine_request_h request = NULL;
    context_engine_response_h response = NULL;
    int ret = context_engine_request_create(&request);
    if (ret != CONTEXT_ENGINE_ERROR_NONE)
        return ret;

    ret = context_engine_request_set_provider(request, provider);
    if (ret == CONTEXT_ENGINE_ERROR_NONE)
        ret = context_engine_request_set_data_keys(request, keys, sizeof(keys) / sizeof(keys[0]));
    if (ret == CONTEXT_ENGINE_ERROR_NONE)
        ret = context_engine_get_context(engine, request, &response);
    context_engine_request_destroy(request);

    if (response) {
        if (ret == CONTEXT_ENGINE_ERROR_NONE)
            ret = context_engine_response_foreach_context(response, on_item, NULL);
        context_engine_response_foreach_failure(response, on_key_failure, NULL);
        context_engine_response_destroy(response);
    }
    return ret;
}
```

To narrow a lookup, set a per-key record limit with `context_engine_request_set_count()`, a collection time range with `context_engine_request_set_time_range()`, user profile IDs (PUIDs) with `context_engine_request_set_puids()`, or a query expression with `context_engine_request_set_query()` before calling `context_engine_get_context()`.

## Monitoring Context Updates

Register an update callback for the data keys you want to monitor. The base privilege covers level 1 updates. For level 2 updates, declare `http://tizen.org/privilege/context.data.sensitive` or `http://tizen.org/privilege/context.data.critical`. Level 3 updates require `http://tizen.org/privilege/context.data.critical`. Obtain user consent for the additional privilege through PPM where privacy management is supported and enabled.

A subscription uses the data keys and optional PUIDs in the request. To receive updates private to a profile, specify its PUID with `context_engine_request_set_puids()`. The callback runs in the main loop. Use the item and its strings inside the callback, and copy any values you need to keep.

```c
static void
on_updated(context_engine_context_h item, void *user_data)
{
    read_item(item);
}

static int
monitor_context(void)
{
    context_engine_request_h request = NULL;
    context_engine_response_h response = NULL;
    int ret = context_engine_request_create(&request);
    if (ret != CONTEXT_ENGINE_ERROR_NONE)
        return ret;

    ret = context_engine_request_set_data_keys(request, keys, sizeof(keys) / sizeof(keys[0]));
    if (ret == CONTEXT_ENGINE_ERROR_NONE)
        ret = context_engine_set_context_updated_cb(engine, request, on_updated, NULL, &response);
    context_engine_request_destroy(request);

    if (response) {
        context_engine_response_foreach_failure(response, on_key_failure, NULL);
        context_engine_response_destroy(response);
    }
    return ret;
}
```

Registration succeeds if at least one requested key can be subscribed to. Check the response for keys that were skipped. Releasing the request and response leaves the subscription active.

When the application finishes, unregister the update callback and release the engine handle:

```c
static void
stop_engine(void)
{
    if (engine) {
        if (connected && subscribed)
            context_engine_unset_context_updated_cb(engine);
        context_engine_deinitialize(engine);
        engine = NULL;
        connected = false;
        subscribed = false;
    }
}
```

## Related information

- Dependencies
  - Since Tizen 10.1
