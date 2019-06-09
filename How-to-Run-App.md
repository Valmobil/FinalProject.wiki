Please clone the project from Git.

<h3>BackEnd:</h3><br>
1. During cloning, agree to create Maven project.<br>
2. Wait while Maven download dependencies.<br>
3. Check that SDK version 1.8.0 (press Ctrl+Shift+Alt+S for that)<br>
4. Switch profile to "local" (application.yml 3rd line) - if we want to use h2 db<br>
5. Switch profile to "dev" (application.yml 3rd line) - if we want to use AWS Postgres (please ask administrator for file with credentials). File should be located: \src\main\resources\credentials\aws\dev-awsdb.properties <br>
6. Run: App.java<br>
***Warning***
If you face issue with "Shorten Command...", please change next settings:
Press on the "AppRunner" button on the top -> Edit Configuration -> AppRunner -> Configuration -> Shorten Command Line -> select "classpath file"

<h3>Frontend:</h3><br>
Start terminal:<br> 
cd src<br>
cd frontend<br>
npm -i<br>
Wait while Node download libraries and index them.<br>
npm run start-js<br>

