Make sure you already have the required JDK installed on your machine.

1. Install Eclipse. The version shouldn't matter but if you want a consistent experience use eclipse Enterprise Edition Version: 2021-03 (4.19.0)
NOTE.. you need to have enterprise edition in order to run a server via the ide. 

2. Download mysql-connector-java-8.0.24.jar it will likely come in some sort of archive, so just extract it somewhere safe, we will be keeping it around for as long as we are working on this project.

3. Create a folder for your Project2E workspace and then open it via eclipse. 

4. Once the Eclipse loads, look up to the navigation bar and traverse Window -> Perspective -> Open Perspective -> Other -> Git and open

5. On the left hand side, you should be provided an option now to clone the repository.

6. Selecting clone git repository, fill in the requested information as below, using your information.
![](https://user-images.githubusercontent.com/44714406/122655783-c89cb480-d11a-11eb-89ff-69e04c3d14ca.png)

7. Click next

8. Select the master branch and then click next.

9. Click finish

10. Right click on the newly created local repo, and then select import projects

11. click on deselect all, on the right hand side

12. Select Trunk and hit finish.

13. At the very top right hand corner of Eclipse you should have a few "Perspectives" that you can swap between, you are currently in the "Git perspective". Go to the Java EE perspective you should now be in a development mode and you should see the project in your file manager.

14. Right click on trunk -> import -> maven -> existing maven projects select application - ear and hit next and finish.

TODO: Insert project preferences here... stuff like save actions... and adding the JRE to Eclipse. 

15. Open up the servers tab on your vertical toolbar. I've seen it on both the right and left side, so I'll just show you a picture of mine.
![](https://user-images.githubusercontent.com/44714406/122656101-5ed1da00-d11d-11eb-8cd1-e15506201554.png)

16. There should be a link that say's something to the effect of "no servers are avail... "  click on that

17. You should be presented now with a list of files, one of them should be JBOSS community open that up and there should be a link to download the toolset. Click that and follow the prompts.

18. You should now be presented with a list of wildfly servers, select Wildfly 23.

19 Hit next until you are presented with a page asking you to name the server.

20. You can name it if you want, I don't think it matters, however, select a home directory for the installation that you can get to easily. Where that is, is up to you. Click alternate JRE and select the JRE 1.8.291.10

21. Above the "Browse button" select download and install runtime.

22. Select the latest version of wildfly 23 and follow the prompts to install the server.

23.Once finished hit keep hitting next and then finish. (I'll clean this up later).

24.You should now be out of the wizard, and looking at your newly created server in eclipse. right click the server -> start

25. The server will now launch. and you will know it's finished launching when it gives you some links to visit to manage the server.

26. Navigate to the *SERVER DIRECTORY*/bin folder in a command line interface and run the appropriate "adduser.EXT" file. sh for linux or .bat for windows. 

27.The prompt is fairly straight forward, just add username and password, you will be using these to access your server.

28.Once finished navigate to http://127.0.0.1:9990 in a browser 

29. It should ask for your username and password that you just created.

30. Navigate deployments -> plus button -> upload deployment 
![](https://user-images.githubusercontent.com/44714406/122656467-6c3c9380-d120-11eb-8395-8f84687079bd.png)

31. "Choose a file" is a link, select that to browse to your copy of mysql-connector-java-8.0.24.jar and upload it.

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



