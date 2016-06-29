Here is an example of how to use the JUnit K3PO framework.  Prior to running the tests the K3PO driver must be running.  (See [k3po-maven-plugin](k3po-maven-plugin))

The javadoc is located [here](http://k3po.io/junit.javadoc/)

```java
import static java.util.concurrent.TimeUnit.SECONDS;
import static org.junit.rules.RuleChain.outerRule;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.DisableOnDebug;
import org.junit.rules.TestRule;
import org.junit.rules.Timeout;
import org.kaazing.k3po.junit.annotation.ScriptProperty;
import org.kaazing.k3po.junit.annotation.Specification;
import org.kaazing.k3po.junit.rules.K3poRule;

public class Example {

    private final K3poRule k3po = new K3poRule()
        .setScriptRoot("local/file/path/to/script");  // appended to src/test/scripts

    private final TestRule timeout = new DisableOnDebug(new Timeout(5, SECONDS));

    @Rule
    public chain = outerRule(k3po).around(timeout);

    @Test
    @Specification({ "script", "script2" })  // scripts can be loaded from jar or from local file system
    @ScriptProperty("location 'tcp://localhost:8005'")
    public void shouldFailWebSocketConnectionWhenServerSendPingFrameWithPayloadFragmented() throws Exception {
        k3po.start();  // All server channels in the scripts bind
        k3po.finish(); // All client channels in the scripts connect
    }
}

```
Note that k3po.start() is done implicitly if not called explicitly.
The ScriptProperty annotation is used to set the values of properties used in the scripts. The input parameter is type String[] so to set multiple properties use syntax like
```
    @ScriptProperty({"property1 'value1'", "property2 'value2'"})
```

K3poRule also provides methods to await or notify barriers in the scripts. This can be useful for coordinating scripts with JMock expectations, or for introducing a delay in script execution, for example:
```java

    @Test
    @Specification({ "script", "script2" })  // scripts can be loaded from jar or from local file system
    public void shouldFailWebSocketConnectionWhenServerSendPingFrameWithPayloadFragmented() throws Exception {
        k3po.start();  // All server channels in the scripts bind
        k3po awaitBarrier("READY");
        Thread.sleep(500);
        k3po.notifyBarrier("TICK_ONE");
        k3po.finish(); // All client channels in the scripts connect
    }
}

```