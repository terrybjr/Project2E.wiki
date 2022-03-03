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

Once eclipse loads we are going to configure our development settings. 

navigate to window -> preferences 

On the general tab uncheck "Always run in background"
![image](https://user-images.githubusercontent.com/44714406/156645602-be5f716c-6162-427a-a430-a90eee709c59.png)

On the General -> Workspace -> build... disable "build automatically", and make sure "save automatically before build" is checked
![image](https://user-images.githubusercontent.com/44714406/156645657-4145a2c1-f3aa-4e67-98b9-7d410d8993e7.png)

On Java -> Installed JRES set this to the JDK we installed. If you have to click add, and then navigate to the install directory.
![image](https://user-images.githubusercontent.com/44714406/156645919-84523a59-e34f-4c95-a53a-c398593e9e87.png)


Go to the Java EE perspective you should now be in a development mode and you should see the project in your file manager.

Right click white space in the project explorer, and select import -> import -> Maven -> Existing Maven projects

Click 'browse' and then select trunk and hit okay.

You should see a bunch of pom files populate in the list, if so, go ahead and click okay. 

Navigate to Window -> Preferences (on MacOS it's under 'Eclipse') and then towards the bottom click on import preferences

![image](https://user-images.githubusercontent.com/44714406/126883460-66f031c4-7bc9-4dd6-a2e7-d9851a3a3b9a.png)

browse to Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\src\main\resources\ and select project_settings.epf

It will prompt you to restart, do so. This file automatically configures our code formatting and everything that I've already set up. If for some reason you want to change your theme back to 'light' you can do so by navigating to window -> preferences -> general -> appearance -> it should be the top selection. Make your change, and restart eclipse.

Our project uses Lombock to generate our getters and setters, and saves us from having to generate a ton of boilerplate code. In your project explorer, expand trunk -> application -> project2E -> right click on project-2e-ejb and hover over build and select configure build path

click libraries -> add-jars  -> browse and add the following jar Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\src\main\resources\lombok-1.18.20.jar

Right click on Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\src\main\resources\lombok-1.18.20.jar in your project explorer, and run as a java application, follow the install prompts and restart eclipse


The project will currently have errors. This is because we need to generate your m2 repository for the project dependencies. Right click on trunk -> Maven -> Maven Install

If this process errors, it's likely your eclipse isn't pointing to the correct jdk version we are using 8 and not 16, for instance on my primary machine at home my JAVA_HOME is set to JDK 16, so I have to manually point to 1.8 (I have no current justification for not just using java 16 other than that's what we use at work)
To check jdk version go to window -> preferences -> Java -> installed JREs--- and manually point this to the install location of your Java 1.8 JDk

Open up the servers tab on your vertical toolbar. I've seen it on both the right and left side, so I'll just show you a picture of mine.
![](https://user-images.githubusercontent.com/44714406/122656101-5ed1da00-d11d-11eb-8cd1-e15506201554.png)

There should be a link that say's something to the effect of "no servers are avail... "  click on that

You should be presented now with a list of files, one of them should be JBOSS community open that up and there should be a link to download the toolset. Click that and follow the prompts.

You should now be presented with a list of wildfly servers, select Wildfly 23.

 Hit next until you are presented with a page asking you to name the server.

You can name it if you want, I don't think it matters, however, select a home directory for the installation that you can get to easily. Where that is, is up to you. Click alternate JRE and select the JRE 1.8.291

Above the "Browse button" select download and install runtime.

Select the latest version of wildfly 23 and follow the prompts to install the server.

Once finished hit keep hitting next and then finish. (I'll clean this up later).

You should now be out of the wizard, and looking at your newly created server in eclipse. right click the server -> start

The server will now launch. and you will know it's finished launching when it gives you some links to visit to manage the server.

Navigate to the *SERVER DIRECTORY*/bin folder in a command line interface and run the appropriate "adduser.EXT" file. sh for linux or .bat for windows. 

The prompt is fairly straight forward, just add username and password, you will be using these to access your server.

Once finished navigate to http://127.0.0.1:9990 in a browser 

It should ask for your username and password that you just created.

30. Navigate deployments -> plus button -> upload deployment 
![](https://user-images.githubusercontent.com/44714406/122656467-6c3c9380-d120-11eb-8395-8f84687079bd.png)

31. "Choose a file" is a link, select that and then browse to Workspace\Project2E\trunk\application\project-2e\project-2e-ejb\src\main\resources\mysql-connector-java-8.0.24.jar and upload it.

32. Keep hitting next and finish.

33.Navigate to Configuration -> Subsystems -> Datasources & Drivers -> Datasources -> Plus Button
![](https://user-images.githubusercontent.com/44714406/122656569-511e5380-d121-11eb-9343-0be2668a8638.png)

34.Follow the wizard.. select mysql -> next -> keep the defaults -> next -> Driver name is a drop down, select the mysql-connector-java-8.0.24.jar -> next 

35, now you need to enter the database information the url is jdbc:mysql://24.242.87.134:3306/project2e and your username and password should be unique. Get in contact with Brian for a new one of those.

36 Hit next and you should be able to test your connection. If it passes.. great!!! you're done, finish the wizard out.

37. Now go back into eclipse right click on trunk -> maven -> install. 

38. Once the install finishes, drill down into trunk -> application -> project-2e -> ear -> target -> right click on project-2e-ear-0.0.1-SNAPSHOT.ear and mark as deployable. If the file isn't showing you might have to right click on the ear project and refresh.

39. The file should now deploy to the running server and the console should be logging the status of the deployment. Everything theoretically should work. If not let Brian know and I can help you debug. In this case... now news is good news. 

40. Since this is a backend only project I'll write a simple rest response so we know everything is up and running and I'll add that here.



