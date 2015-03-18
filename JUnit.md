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
import org.kaazing.k3po.junit.annotation.Specification;
import org.kaazing.k3po.junit.rules.K3poRule;

public class Example {

    private final K3poRule k3po = new K3poRule()
        .setScriptRoot("local/file/path/to/script");  // appended to src/test/scripts

    private final TestRule timeout = new DisableOnDebug(new Timeout(5, SECONDS));

    @Test
    @Specification({ "script", "script2" })  // scripts can be loaded from jar or from local file system
    public void shouldFailWebSocketConnectionWhenServerSendPingFrameWithPayloadFragmented() throws Exception {
        k3po.start();  // All server channels in the scripts bind
        k3po.finish(); // All client channels in the scripts connect
    }
}

```