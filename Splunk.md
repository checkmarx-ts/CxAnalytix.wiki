# Forwarding Data to Splunk

The [Splunk Universal Forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html) can be used to send data to Splunk Enterprise or Splunk Cloud.  Please refer to the Splunk website for information about installing and configuring the Universal Forwarder.


## Configuring the Universal Forwarder

Assuming an installed forwarder is able to connect to the desired Splunk instance, create the [`inputs.conf`](https://docs.splunk.com/Documentation/Splunk/8.0.2/Admin/Inputsconf) file at the appropriate location (e.g. `\etc\apps\splunkclouduf\default\inputs.conf`).  In the [`inputs.conf`](https://docs.splunk.com/Documentation/Splunk/8.0.2/Admin/Inputsconf) file, create monitoring stanzas appropriate for each type of record. An example of `inputs.conf`:

```
[monitor://{path to logs}/CxAnalytixService*log*]
sourcetype=CxAnalytix_app

[monitor://{path to logs}/sast_scan_summary*log*]
sourcetype=CxAnalytix_sast_summary

[monitor://{path to logs}/sast_scan_detail*log*]
sourcetype=CxAnalytix_sast_detail

[monitor://{path to logs}/sast_project_info*log*]
sourcetype=CxAnalytix_sast_project_info

...

```


## Configuring the Source Types on the Server

The source types on the Splunk server need to be configured to appropriately parse JSON.  This can be done using [`props.conf`](https://docs.splunk.com/Documentation/Splunk/8.0.2/Admin/Propsconf) or through the Splunk UI.  (The use of [`props.conf`](https://docs.splunk.com/Documentation/Splunk/8.0.2/Admin/Propsconf) on the server side is only supported in Splunk Enterprise.)  A source type should be created the matches each record output source types as defined in [`inputs.conf`](https://docs.splunk.com/Documentation/Splunk/8.0.2/Admin/Inputsconf).  The following 2 configuration options need to be added to the sourcetype:

```
LINE_BREAKER=([\r\n]+)\
KV_MODE=json
TRUNCATE=0
SHOULD_LINEMERGE=false
```
