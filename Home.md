# TeamCityBadges

## How to configure and install it

Clone this report and run:

```
$ npm install
```

Add the TC build server to config.json file.
```
{
    "TEAMCITY"   : "{TeamCity_Build_Server}"
}
```

Install the service with nssm: https://nssm.cc/commands

```
nssm install TCBadge node "{apppath}server.js" {TeamCityUser} {password}
nssm start TCBadge
```


By default it is pointing port 5001. To change it update file server.js line 51.

Go to:
``` 
localhost:5001/{TeamCity_build}/ to see the build log.
localhost:5001/{TeamCity_build}/status.png
localhost:5001/{TeamCity_build}/link
```
Create a app on the IIS with a sub-domain like builds.severname.com

On the webconfig add this redirect rules:

 - For
```
build.servername.com/TeamCity_Branch/link
```
  the application returns
``` 
build.servername.com/viewLog.html?buildId=12431&tab=buildResultsDiv&buildTypeId={TeamCity_Branch}
``` 
will be redirected to TeamCity_Build_server with the same parameters.

 - For
```
build.servername.com/{TeamCity_Branch}/status.png
```
  the application returns the image from [shields.io](http://shields.io) service with the information of the last build
```
http://img.shields.io/badge/Tests%20failed:%204,%20passed:%20146-FAILURE-red.svg
```
So the web config file should something like that:
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <rewrite>
           <rules>
                <rule name="Badge" patternSyntax="Wildcard" stopProcessing="true">
                    <match url="*.svg" />
                    <conditions logicalGrouping="MatchAll" trackAllCaptures="false" />
                    <action type="Redirect" url="http://img.shields.io/{R:1}.svg" redirectType="Found" />
                </rule>
                <rule name="Link" patternSyntax="Wildcard" stopProcessing="true">
                    <match url="viewLog.html*" />
                    <conditions logicalGrouping="MatchAll" trackAllCaptures="false" />
                    <action type="Redirect" url="http://{TeamCity_Build_Server}/viewLog.html?{R:1}" redirectType="Found" />
                </rule>
                <rule name="ReverseProxyInboundRule1" stopProcessing="true">
                    <match url="(.*)" />
                    <conditions logicalGrouping="MatchAll" trackAllCaptures="false" />
                    <action type="Rewrite" url="http://localhost:5001/{R:1}" />
                </rule>
            </rules>
        </rewrite>
    </system.webServer>
</configuration>
```

Finally we only have to add that code to the Readme project page:
```
<a href="http://{server_app_path}/{teamCityBuildName_branch}/link" target="_blank">
 ![Build Status](http://{server_app_path}/{teamCityBuildName_branch}/status.png)
</a>
```