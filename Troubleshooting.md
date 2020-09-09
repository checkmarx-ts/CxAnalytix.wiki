# Troubleshooting

## Configuration file missing
If you get this error:

```
Unhandled Exception: System.TypeInitializationException: The type initializer for 'CxAnalytix.Configuration.Config' threw an exception. ---> System.IO.FileNotFoundException: Configuration file missing.
   at CxAnalytix.Configuration.Config..cctor() in c:\programdata\checkmarx\CxAnalytix\Configuration\Config.cs:line 26
   --- End of inner exception stack trace ---
   at CxAnalytixCLI.Program.Main(String[] args) in c:\programdata\checkmarx\CxAnalytix\CxAnalytixCLI\Program.cs:line 47
```

Try setting your current directory to the same directory as the CxAnalytixCLI.dll e.g.

```cd C:\ProgramData\checkmarx\CxAnalytix\artifacts\Release\```


## Trace Network I/O

All network I/O can be captured by adding a logger to the log4net configuration with the following lines:

```
<logger name="CxRestClient.IO">
    <level value="TRACE_NETWORK" />
</logger>
```
