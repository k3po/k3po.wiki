### Example use of K3poRule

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
    public RuleChain chain = outerRule(k3po).around(timeout);

    @Test
    @Specification({ "script", "script2" })  // scripts can be loaded from jar or from local file system
    @ScriptProperty("location 'tcp://localhost:8005'")
    public void shouldFailWebSocketConnectionWhenServerSendPingFrameWithPayloadFragmented() throws Exception {
        k3po.start();  // All server channels in the scripts bind
        k3po.finish(); // All client channels in the scripts connect
    }
}

```
### K3poRule lifecycle

- Prior to the execution of each test method, K3poRule transmits scripts specified in the Specification annotation to the K3PO driver which then does a bind for each accept and then waits before executing the scripts any further.
- k3po.start() tells the k3po driver to continue execute the scripts, starting with the connects. k3po.start() is done implicitly when k3po.finish() is called if not called explicitly. 
- k3po.finish() must be called in each test method. It waits for the scripts to finish executing. However it does NOT disconnect any network connections remaining open after executing the script. And any further events (such as data beinf received) which occur after the end of the scripts will not result in any errors. So script only need to specify as many events (especially reading of data) that need to be specifically verified.
- After the execution of the test method, cleanup is done including disconnecting any remaining open connections made by the scripts and unbinding the accepts.
- The test is failed if the driver observes events different from those specified in the scripts. If any events in the scripts do not occur, the k3po.finish() method will hang, so use of a Timeout as shown in the example above is strongly recommended. In that case, the test will fail with a timeout. In both cases (timeout or unexpected events) the reported exception will include script differences between expected and actual (observed) scripts.


### Annotations

The ScriptProperty annotation is used to set the values of properties used in the scripts. The input parameter is type String[] so to set multiple properties use syntax like
```
    @ScriptProperty({"property1 'value1'", "property2 'value2'"})
```
It is also possible to set hexadecimal property values, for example:
```
@ScriptProperty("secondStreamReplyFrameType [0x40 0x00 0x00 0x01]")
```

### Barriers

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