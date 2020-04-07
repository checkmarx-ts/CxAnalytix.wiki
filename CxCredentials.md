### Credentials Configuration

An example of the unencryped credentials configuration element is shown below:

```
<CxCredentials Username="foo" Password ="bar" Token="" />
```
Note that at the first run of the program, this element is encrypted.  To change the configuration parameters, replace the encrypted element with the unencrypted element as shown above.  Each attribute can be configured as follows:

| Attribute | Description |
| --- | --- |
| Username | The Checkmarx SAST username to use when authenticating with the Checkmarx API. |
|Password| The password for the user account to use when authenticating with the Checkmarx API. If there are special characters in the password, they need to be encoded.  (e.g. `&` = `&amp;`)|
|Token| Not currently supported.|
