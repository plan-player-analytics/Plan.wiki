![Plan Header](https://puu.sh/vQyow.jpg)
# WebAPI Specification

**Under Construction**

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

## API Methods