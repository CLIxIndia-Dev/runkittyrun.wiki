To change where data is logged to, you can pass it an `api` parameter:

```
api=/some/path/here
```

For example, configuring the logging endpoint to `/foo` as below:

```
https://www.example.com/runkittyrun?api=/foo
```

Would attempt to send the application log data to:

```
https://www.example.com/foo
```

You will be expected to have some server-side API at `/foo` that handles data collection.

If no `api` parameter is included, the application will attempt to log to QBank's API located at `https://<current hostname>:8080/api/v1/logging/genericlog`.

# Logged Event Details
![Run Kitty Run Logging Information](https://www.dropbox.com/s/4easj6kfruo77fu/RKR_logging.png?raw=1)