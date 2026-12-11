# Global Configuration (/en/docs/db/config)



Before performing any database operations, you can optionally configure global settings using the `init()` function.

* If omitted, Zvec automatically applies sensible defaults — typically tuned to your system's available memory, CPU, and environment.
* Use `init()` when you need to customize settings, such as
  * Adjusting log verbosity or output format
  * Controlling concurrency (e.g., query thread count)

<Callout className="text-base" type="info">
  Call `init()` once, and only at application startup — before any collections are created or opened. It is not intended for runtime reconfiguration.
</Callout>

## Configuration Example [#configuration-example]

<CodeBlockTabs defaultValue="Python" groupId="code-demo">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Python">
      Python
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Node.js">
      Node.js
    </CodeBlockTabsTrigger>

    <CodeBlockTabsTrigger value="Java">
      Java
    </CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Python">
    ```python  title="Global configuration" 
    import zvec

    # [!code word:init]
    zvec.init(
        log_type=zvec.LogType.CONSOLE,
        log_level=zvec.LogLevel.WARN,
        query_threads=4,
    )
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Node.js">
    ```ts  title="Global configuration"
    import { ZVecInitialize, ZVecLogLevel, ZVecLogType } from "@zvec/zvec";

    // [!code word:ZVecInitialize]
    ZVecInitialize({
        logType: ZVecLogType.CONSOLE,
        logLevel: ZVecLogLevel.WARN,
        queryThreads: 4
    });
    ```
  </CodeBlockTab>

  <CodeBlockTab value="Java">
    ```java  title="Global configuration"
    import org.zvec.binding.*;

    // [!code word:initialize]
    try (ConfigData config = new ConfigData()) {
        config.setConsoleLog(LogLevel.WARN);
        config.setQueryThreadCount(4);
        Zvec.initialize(config);   // [!code highlight]
    }
    ```
  </CodeBlockTab>
</CodeBlockTabs>

* Logs messages to the **console** at `WARN` level or higher.
* Limits query execution to 4 threads.

For a complete list of configuration options and advanced tuning parameters, please refer to the <a href="/api-reference/">API Reference</a>.
