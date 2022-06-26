With each update we can launch a prototype of a feature so that whoever uses the IF can test and
give feedback on it, it is possible to enable feature previews using the View feature preview
system.

By default, no prototype or feature preview is enabled, you must explicitly enable it.

```java
ViewFrame.install(...)
```

> If you have previously enabled a feature preview and it has been released and you happen to have
> forgotten to remove that section of code, an alert will be sent to the logger for you to remove it.