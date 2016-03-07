Here is a sample configuration for the k3po-maven-plugin

```xml
<plugin>
    <groupId>org.kaazing</groupId>
    <artifactId>k3po-maven-plugin</artifactId>
    <version>develop-SNAPSHOT</version>
    <configuration>
        <skipTests>${skipITs}</skipTests>
    </configuration>
    <executions>
        <execution>
            <goals>
                <!-- Starts in pre-integration-tests -->
                <goal>start</goal>
                <!-- Stops in post-integration-tests -->
                <goal>stop</goal>
            </goals>
        </execution>
    </executions>
    <dependencies>
        <!-- Dependencies to Specification Projects can go here -->
    </dependencies>
</plugin>
```

If you are running tests in an IDE, you can start the driver from the command line by running
`mvn k3po:start -Dmaven.k3po.daemon=false`

You can run k3po directly in eclipse via the debug configuration.  When doing so eclipse will automatically resolve project and test dependencies as they change.  Below is a screen shot of the recommended eclipse settings.

![k3po settings in eclipse run/debug configurations]

Create a new configuration of type Maven Build:
- Base Directory: ${workspace_loc:/specification/ws}
- Goals: k3po.start
- Resolve Workspace Artifacts: checked
- Add parameter: 
  - Parameter Name: maven.k3po.daemon
  - Parameter Value: false

note: for the above example the project was specification.ws.

Once setup as a debug configuration, it is recommended that you "run it"

