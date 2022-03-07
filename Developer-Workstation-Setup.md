# Software Setup

Make sure you already have the required JDK installed on your machine. At the time of writing that version is JDK 8u291
Make sure that the Environment Variable  JAVA_HOME is pointing to the install directory for your JDK.
You should also add Java to your PATH variable. You should be able to execute the java -version command. If you don't know how to do this there are tons of tutorials online.

Install Eclipse. The version shouldn't matter but if you want a consistent experience use eclipse Enterprise Edition Version: 2021-03 (4.19.0)
NOTE.. you need to have enterprise edition in order to run a server via the ide. 

If you do not have git installed, now is a good time to do so, https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

Find some way to clone the repository to your workspace. I personally use Git Kraken as a user-friendly GUI for git management. But it's not required, if you want to use the command line go for it.

In my case The workspace I've created for this tutorial is in the following directory:
C:\Workspaces\Dun-Gen

In the below image, you can see that I'm cloning the project via Git Kraken, it has direct integration with Github and you can login to your account and access your repositories.
![image](https://user-images.githubusercontent.com/44714406/156644544-91ba962a-c042-49da-8060-433447c8314f.png)

Launch Eclipse and then select the root directory of your cloned project as the workspace. 

In my case this is now the C:\Workspaces\Dun-Gen\Project2E directory.

# Development Settings

Once eclipse loads we are going to configure our development settings. 

navigate to window -> preferences 

On the general tab uncheck "Always run in background"
![image](https://user-images.githubusercontent.com/44714406/156645602-be5f716c-6162-427a-a430-a90eee709c59.png)

On the General -> Workspace -> build... disable "build automatically", and make sure "save automatically before build" is checked
![image](https://user-images.githubusercontent.com/44714406/156645657-4145a2c1-f3aa-4e67-98b9-7d410d8993e7.png)

On Java -> Installed JRES set this to the JDK we installed. If you have to click add, and then navigate to the install directory.
![image](https://user-images.githubusercontent.com/44714406/156645919-84523a59-e34f-4c95-a53a-c398593e9e87.png)
Make sure to check it once you are finished adding it.

On Validation click disable all and hit apply.
![image](https://user-images.githubusercontent.com/44714406/156646364-399053cf-5882-4d13-b4be-98e2b0f7a7d8.png)

On Maven -> Installations 
We will set the Maven to our own local installation similar to our JDK.
![image](https://user-images.githubusercontent.com/44714406/156646708-64aba53f-74d3-4ef4-9c93-dc1d4473cd52.png)

On Java -> Editor -> Save Actions
Check it how you see here.
![image](https://user-images.githubusercontent.com/44714406/156646912-e51cfd9a-a777-461d-8b2f-d2a470398158.png)

Then go into configure and match the following pictures.
![image](https://user-images.githubusercontent.com/44714406/156647004-91417c04-14a7-49d4-a568-bd22d6f3e238.png)
![image](https://user-images.githubusercontent.com/44714406/156647066-51c03c5b-ee24-4014-b75c-473dcf17b0cc.png)
![image](https://user-images.githubusercontent.com/44714406/156647126-92035f7a-4924-4559-86b2-48090065051f.png)
If it wasn't mentioned above assume you don't have to change it.

On Java -> Code Style click "Edit" and then put 'p' for the prefix 
![image](https://user-images.githubusercontent.com/44714406/156647417-9cfec022-4c1f-4fef-8383-6ce793f57232.png)

Apply all of your changes.

# Importing the Project

Go to the Java EE perspective, you can navigate between perspectives at the top right.
![image](https://user-images.githubusercontent.com/44714406/156647693-de90fd3a-35a4-4f36-98e9-70260595759b.png)

You should now be starting at an empty project.

In the project explorer click on import -> Maven -> Existing Maven Projects
![image](https://user-images.githubusercontent.com/44714406/156648011-4a29cb46-8019-488c-84b5-7f492383ae50.png)

Click 'browse' and then select trunk and hit okay.

You should see a bunch of pom files populate in the list, if so, go ahead and click okay. 
![image](https://user-images.githubusercontent.com/44714406/156648229-61717c54-5065-4ba9-9905-8f724b335543.png)

You should now have the project imported into eclipse.

# Dependencies
Our project uses Lombock to generate our getters and setters, and saves us from having to generate a ton of boilerplate code. In your project explorer, expand trunk -> application -> project2E -> right click on project-2e-ejb and hover over build and select configure build path

click libraries -> add-jars  -> browse and add the following jar Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\src\main\resources\lombok-1.18.20.jar

Right click on Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\Referenced Libraries\lombok-1.18.20.jar in your project explorer, and run as a java application, follow the install prompts and restart eclipse
![image](https://user-images.githubusercontent.com/44714406/156648900-d66f647f-3616-461e-b8c6-c3156442b028.png)


The project will currently have errors. This is because we need to generate your m2 repository for the project dependencies. Right click on trunk -> Maven -> Maven Install

If this process errors, it's likely your eclipse isn't pointing to the correct jdk version we are using 8 and not 16, for instance on my primary machine at home my JAVA_HOME is set to JDK 16, so I have to manually point to 1.8 (I have no current justification for not just using java 16 other than that's what we use at work)
To check jdk version go to window -> preferences -> Java -> installed JREs--- and manually point this to the install location of your Java 1.8 JDk

If everything has gone well so far!, you will see the following in your console!
![image](https://user-images.githubusercontent.com/44714406/156649296-146095e7-de19-4f06-8357-a52fabb31053.png)

Then check the following directory for the deployable ear file
![image](https://user-images.githubusercontent.com/44714406/156649365-e9ab4c56-f46e-4dc7-810d-4268ee62c8ba.png)

Awesome! you've built the Dun-Gen backend application.

Now we need a local dev server to deploy the application on.

# Server Install

Open up the "Servers Tab" near the bottom 
![image](https://user-images.githubusercontent.com/44714406/156649602-93b888d1-4064-49f3-afb4-79da19a0d151.png)

Click on the hyperlink "No servers...."

You should be presented now with a list of files, one of them should be JBOSS community open that up and there should be a link to download the toolset. Click that and follow the prompts.

You should now be presented with a list of wildfly servers, select Wildfly 23.
![image](https://user-images.githubusercontent.com/44714406/156649843-18de8c93-9e9a-4329-9b26-a22485474526.png)

 Hit next until you are presented with a page asking you to name the server.

You can name it if you want, I don't think it matters.

If this is your first time installing a server you will see a "Download and install runtime" hyperlink, select that.

Select the latest version of wildfly 23 and follow the prompts to install the server.

I put my "Install folder" in C:\Users\l33tc\Documents\Development\Servers

Now select an alternate JRE and select our JDK that we installed earlier.

Hit next and then finish.
![image](https://user-images.githubusercontent.com/44714406/156650704-953bf8b8-0fb0-4eb0-b4d7-d8fe0d0b45a0.png)


You should now be out of the wizard, and looking at your newly created server in eclipse. right click the server -> start

The server will now launch. and you will know it's finished launching when it gives you some links to visit to manage the server.
![image](https://user-images.githubusercontent.com/44714406/156650868-4f484602-6a0b-4694-a308-9cd73b0daea4.png)

# Configure Server
We now need to configure the server, all of the database connection magic happens via the application server. 

Navigate to the following directory: C:\Users\l33tc\Documents\Development\Servers\wildfly-23.0.2.Final\bin
For you it will be different obviously...

We now need to add an administrator to the server.
Run the appropriate add-user.EXT program. For Windows it's add-user.bat, for linux is .sh...etc

The command line will prompt you as to what type of user we want to add.. we want to add a Manager.

We then want to give the user a name eg. Admin

We then give the user a password... make it what you want... just dont forget it.

Hit enter when it asks you for groups... and then type yes and then no for the following prompts

Now that a user has been created we want to enter the the following into a browser: http://127.0.0.1:9990


The prompt is fairly straight forward, just add username and password, you will be using these to access your server.

This is the management console for our application server. It is here that a GUI is hosted to manage our dependencies. 

Navigate deployments -> plus button -> upload deployment 
![](https://user-images.githubusercontent.com/44714406/122656467-6c3c9380-d120-11eb-8395-8f84687079bd.png)

"Choose a file" is a link, select that and then browse to Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\src\main\resources\mysql-connector-java-8.0.24.jar and upload it.

This file that we just uploaded is the interface that teaches our server how to communicate with our database.

Keep hitting next and finish.

We now want to hook up our database.

Navigate to Configuration -> Subsystems -> Datasources & Drivers -> Datasources -> Plus Button
![](https://user-images.githubusercontent.com/44714406/122656569-511e5380-d121-11eb-9343-0be2668a8638.png)

Follow the wizard.. select mysql -> next -> keep the defaults -> next -> Driver name is a drop down, select the mysql-connector-java-8.0.24.jar -> next 

IF CONNECTING TO MY DATABASE Use the following JDBC URL: jdbc:mysql://76.201.21.60:3306/project2e-*YOURNAME*
IF CONNECTING TO YOUR OWN DATABASE use the appropriate IP address.
Now you need to enter the database information the url is jdbc:mysql://76.201.21.60:3306/project2e-brian
The username will be dun-gen-app. The password can be obtained from Brian.
Hit next and you should be able to test your connection. If it passes.. great!!! you're done, finish the wizard out. 

## Auth Setup.
To get SSO working with wildfly and java EE. We need to perform a single administrative task. Assuming you have Wildfly 23 installed, we needed to install a key cloak adapter to our server. This provides the server with the information it needs to handle the auth, and propagate the security from the Rest layer to the EJB layer.... More on that later.
The adapter can be installed from this link https://www.keycloak.org/downloads.
For you convenience it resides within this project already within the Project2E/Setup-Files directory.

This file needs to be extracted and then the contents copied to the Wildfly directory. You will see it's files match up. So they should copy smoothly.
![image](https://user-images.githubusercontent.com/44714406/156954986-a9038d33-b659-4289-beac-d4d8c6441bd0.png)

Once finished, you will navigate to your servers bin directory via a console and execute the following in the command line.

jboss-cli.bat --file=adapter-install-offline.cli

If everything goes smoothly you will see this.
![image](https://user-images.githubusercontent.com/44714406/156955176-e1d86c3b-b28c-4aad-ad51-caaf8e1d8a4a.png)

## Running the application.
Now go back into eclipse right click on trunk -> maven -> install. 

Once the install finishes, drill down into trunk -> application -> project-2e -> ear -> target -> right click on project-2e.ear and mark as deployable. If the file isn't showing you might have to right click on the ear project and refresh.

The file should now deploy to the running server and the console should be logging the status of the deployment. Everything theoretically should work. If not let Brian know and I can help you debug. In this case... now news is good news. 

You should now be able to Navigate to the following and visit the REST api.

http://localhost:8080/project-2e-ws/api/apiee/index.html
![image](https://user-images.githubusercontent.com/44714406/156657309-e2aed25f-5e27-4cd9-9f0f-d92411ef7cdc.png)

The debug log file is located at 
C:\Users\l33tc\Documents\Development\Servers\wildfly-23.0.2.Final\standalone\log

![image](https://user-images.githubusercontent.com/44714406/156657723-b1c4f407-ce40-4868-b0dc-f8e0fadd7c6b.png)

If you are presented with a keycloak login form. Create an account and Ping Brian to have an administration role placed on you so you can access the API page. 



