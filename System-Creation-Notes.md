# SSO
## Keycloak
To get SSO working for keycloak I installed Keycloak on my laptop-server. Instructions for doing so can be found at: https://www.keycloak.org/getting-started/getting-started-zip
The above link walks you through the installation process as well as logging into your first secured application via Keycloak.

To secure an application with Keycloak then, it is recommended that you create a new "Realm" as Master is reserved for Keycloak administration.
I created a Realm for Dun-Gen

![image](https://user-images.githubusercontent.com/44714406/156953562-b31e803f-2771-4f92-8505-cc430074fe3f.png)

After that I created a Client for our application, again the client is named Dun-Gen.
These are my client settings. I'm not super sure what the some of the settings are... I'll do some research into things like Root URL. I'm not sure they make much of a difference, because we specify the security URL paths in Java. 

![image](https://user-images.githubusercontent.com/44714406/156953713-7f5ff04a-c6fb-4d5c-93a5-5683a9a0ab73.png)

We then add the roles we would like to add to our users. Make sure you are doing this under the Realm you created.
![image](https://user-images.githubusercontent.com/44714406/156953934-692bcb1a-2756-460a-82fb-230af795bab6.png)

From There you can add a user/users to your application.

![image](https://user-images.githubusercontent.com/44714406/156954080-76ea1b51-bd8d-4321-ba51-84ccb7d8c7bd.png)

You can also setup user self-registration.

![image](https://user-images.githubusercontent.com/44714406/156954142-e42111bb-3544-48d4-bab2-d7fa58346605.png)

_On the above point... TODO: I still need to figure out how we can assign a "USER" role to our application. We just might end up requiring them to have an authenticated context at all... Maybe the API can add roles? hmm..._

From here we can add roles the user. 

![image](https://user-images.githubusercontent.com/44714406/156954435-4e5eeafe-a4fa-4798-9cb6-1d0bee933b86.png)

Now when the user logs into a secure system they will gain the valid roles and this is all done by the third party system. We can even add logins from google and other social accounts that way the user doesn't have to register an email with us. 

## Application
To get SSO working with wildfly and java EE. We need to perform a single administrative task. Assuming you have Wildfly 23 installed, we needed to install a key cloak adapter to our server. This provides the server with the information it needs to handle the auth, and propagate the security from the Rest layer to the EJB layer.... More on that later.
The adapter can be installed from this link https://www.keycloak.org/downloads.
For you convenience it resides within this project already within the Project2E/Setup-Files directory.

This file needs to be extracted and then the contents copied to the Wildfly directory. You will see it's files match up. So they should copy smoothly.
![image](https://user-images.githubusercontent.com/44714406/156954986-a9038d33-b659-4289-beac-d4d8c6441bd0.png)

Once finished, you will navigate to your servers bin directory via a console and execute the following in the command line.

jboss-cli.bat --file=adapter-install-offline.cli

If everything goes smoothly you will see this.
![image](https://user-images.githubusercontent.com/44714406/156955176-e1d86c3b-b28c-4aad-ad51-caaf8e1d8a4a.png)

The server is now ready to rock.

In Java we need to add a couple files... in the ejb project we need to add the following file src/main/resources/META_INF/jboss-ejb3.xml
contents

`<?xml version="1.1" encoding="UTF-8"?>
<jboss:ejb-jar xmlns:jboss="http://www.jboss.com/xml/ns/javaee"
    xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:s="urn:security:1.1"
    xsi:schemaLocation="http://www.jboss.com/xml/ns/javaee http://www.jboss.org/j2ee/schema/jboss-ejb3-2_0.xsd
                     http://java.sun.com/xml/ns/javaee http://www.jboss.org/j2ee/schema/jboss-ejb3-spec-2_0.xsd
                     http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/ejb-jar_3_1.xsd"
    version="3.1" impl-version="2.0">
    <assembly-descriptor>
        <s:security>
            <ejb-name>*</ejb-name>
            <s:security-domain>keycloak</s:security-domain>
        </s:security>
    </assembly-descriptor>
</jboss:ejb-jar>`

This file basically gives the instructions to the EJB layer, where to look for the authenticated user. This means security authentication propagation will occur between the REST and EJB projects.
If this file does not exist we will have access to the security context in the REST app but the EJB context will be null.

In the Web project we need to add a couple files:
src/main/webapp/WEB-INF/jboss-web.xml

`<?xml version="1.0" encoding="UTF-8"?>
<jboss-web>
	<security-domain>keycloak</security-domain>
</jboss-web>`

This file declares our security domain, similar to the matching ejb.xml... I believe the default is the "other" domain... 

src/main/webapp/WEB-INF/keycloak.json

`{
  "realm": "Dun-Gen",
  "auth-server-url": "http://76.201.21.60:8080/",
  "ssl-required": "external",
  "resource": "Dun-Gen",
  "public-client": true,
  "confidential-port": 0
}`

This file points to the realm we created, the url to the keycloak server instance and the client.

The last thing we need to do is add/update our src/main/webapp/WEB-INF/web.xml file 
`<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
   metadata-complete="false">
   
   <security-constraint>
        <web-resource-collection>
            <url-pattern>/api/user/userSecure</url-pattern>
            <url-pattern>/api/user/adminSecure</url-pattern>
            <url-pattern>/api/apiee/*</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>USER</role-name>
        </auth-constraint>
    </security-constraint>
    <login-config>
        <auth-method>KEYCLOAK</auth-method>
        <realm-name>Dun-Gen</realm-name>
    </login-config>
</web-app>`
We specify the URLS we want to protect as well as the login authentication method.

This is enough to get our web app to redirect un-authenticated connections to the Keycloak service. 

## Note on versions of wildfly past 24.
Wildfly recently made updates to the server to smartly connect to Keycloak without the use of the Adapter. This is all well and good... but it turns out you still need to define the security domain for Keycloak within the standalone.xml file. This typically happens when we run the Adapter installer. I didn't want to mess with it so we are sticking to 23 for now until I work up the courage to figure that out... anyways here are the changes that need to be made when using versions 25+. 

In our web.xml file, the "auth-method" tag now needs to refer to OIDC.
In our jboss-web.xml the security-domain needs to refer to "other".. I believe this is wrong actually.. and needs to still needs to refer to keycloak... or something.. but wildfly only ships with the "other" domain. 
In our jboss-ejb3.xml repeat ^^
Rename keycloak.json to oidc.json.
This will get our system to work like normal.. but the system will not propagate context from jax.rs to EJB... I intend to fix this at some point... but for now wildfly 23 works just fine.


# HTTPS and Live hosting.
In order to get HTTPS working, we use a proxy... namely cloudflare.com... more on that later...

## Proxy setup in Wildfly. 
To get the proxy working needed to add the values proxy-address-forwarding-"true" to the below in standalone.xml
<subsystem xmlns="urn:jboss:domain:undertow:12.0" default-server="default-server" default-virtual-host="default-host" default-servlet-container="default" default-security-domain="other" statistics-enabled="${wildfly.undertow.statistics-enabled:${wildfly.statistics-enabled:false}}">
            <buffer-cache name="default"/>
            <server name="default-server">
                <http-listener name="default" socket-binding="http" redirect-socket="https" enable-http2="true" proxy-address-forwarding="true"/>
                <https-listener name="https" socket-binding="https" security-realm="ApplicationRealm" enable-http2="true" proxy-address-forwarding="true"....

To Force HTTPS to enable need to edit the following
   <interface name="public">
            <inet-address value="${jboss.bind.address:0.0.0.0}"/>
        </interface>


To Have Dun-Gen.com not require a :8080 need to set the port number to 80
<socket-binding name="http" port="${jboss.http.port:80}"/>









