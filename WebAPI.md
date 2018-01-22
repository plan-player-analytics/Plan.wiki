![Plan Header](https://puu.sh/vQyow.jpg)
# WebAPI Specification

> **WebAPI is going to be replaced with a newer system in 4.2.0 & this page will not be accurate in terms of addresses and return codes.** This is because WebAPI does not benefit 3rd parties as an API & is thus a wrong name for the system.

Page Version: **4.0.2**

## Calling the WebAPI

The Webserver on Plan runs WebAPI as well. It is mostly used to connect Bukkit and Bungee servers and transfer data between them.
This means that it is not for obtaining data, but rather a way to call methods on a specific server.

WebAPI is served via `<webserverip>/api/<apimethod>`
Only POST requests are allowed with the WebAPI to prevent accidental WebAPI calls from a browser.

If you want to call WebAPI from a Plugin on a server, you can access the WebAPI directly with the java code.  
`<ApiMethod> api = MiscUtils.getIPlan().getWebServer().getWebAPI().getWebAPI(<ApiMethod>.class)`  
Some WebAPI java methods offer multiple sendRequest methods, so view the class before deciding which method to invoke.

Please note that Plan webserver can also be running with a SSL Certificate, in HTTPS mode.

## HTTP Variables

Variable | Value
-- | --
Method | POST
Content-Type | application/x-www-form-urlencoded
charset | ISO-8859-1
content | See **Parameters**
Content-Length | actual length (characters)

### Parameters

Parameters of the request go in the content of the POST Request.  
Parameters should be defined with `parameterName=value` and separated with characters `;&` (For example `sender=someUUID;&uuid=anotherUUID`)

### Required Parameters

Every WebAPI requires at least a sender (ServerUUID) as a parameter. ServerUUID should be one in the Plan database, otherwise the request will be forbidden.

### Responses
Response | Cause
-- | --
200 OK | Call was successful
400 Bad Request | API method doesn't exist, Required Variable is missing or method can not be called on this server, response body specifies reason.
403 Forbidden | Request was denied due to invalid Sender (Not in DB) or invalid accessKey on some methods.
404 Not Found | Used as 'false' response

## API Methods

... | **PingWebAPI** | Description
--- | --- | ---
Call | `<address>/api/pingwebapi` | 
Required Parameters | sender | UUID of the server sending the request.
Additional Parameters | accessKey | AccessKey generated on RequestSetupWebAPI-request, bypasses sender check if correct on Bukkit.
Additional Parameters | webAddress | Bungee WebServer Address sent by Bungee on connection attempt

**Bungee Action**:  
- Call method BungeeServerInfoManager#serverConnected(UUID)
  - If Server has connected on this server instance, re-send config settings
  - Else: If server info can be found from DB, attempt connection to Bukkit server via PingWebAPI without AccessKey.

**Bukkit Action**  
- If WebServer is not running in WebAPI mode
  - Save new Bungee WebAddress if present
  - Call BukkitInformationManager#updateConnection
    - If Bungee Standalone Mode is enabled, return.
    - Fetch Bungee WebAddress from File
    - If Address was found, attempt connection to Bungee via PingWebAPI

... | **ConfigurationWebAPI** | Description
--- | --- | ---
Call | `<address>/api/configurationwebapi` | 
Required Parameters | sender | UUID of the sending server
Additional Parameters | accessKey | AccessKey generated on RequestSetupWebAPI-request, bypasses sender check if correct on Bukkit.  
Additional Parameters | Config.Setting.Path | Path of a setting in the config file and the value to change the setting to. (Can contain many per request)

**Bungee Action**
- Bad Request, not callable on Bungee.

**Bukkit Action**
- Check Bungee override settings, if config is overridden, return Success.
- Change differing settings to new settings and restart Plan.
- Return Success.


**Under Construction**