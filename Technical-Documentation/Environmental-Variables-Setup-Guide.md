When running the application on local-host you will need to set up environmental variables. This is a guide on how to setup these environmental variables in IntelliJ by editing the run configuration. 

**NOTE ./gradlew bootRun will not work with this method. The app will need to be run through TabApplication.**

## Step 1: Create a .env file at the root directory.
The configuration requires a .env file to read the variables from. By creating the .env file at the root directory, all other files will have access to the variable.

## Step 2: Populate the .env file with any variables our app requires. 
The variables should be assigned values in the same format as shown in the below image. The currently required variables for our app are: **PERSISTENT_DATABASE_USERNAME**, **PERSISTENT_DATABASE_PASSWORD**, **H2_DATABASE_USERNAME**, **H2_DATABASE_PASSWORD**, **EMAIL_USERNAME**, **EMAIL_PASSWORD**, and **API_KEY**. (Consult Jackie if you want a copy of the .env file)\
![image](uploads/ef26d4b316b66eea48e9163c9de423cb/image.png)

## Step 3: Get EnvFile plugin 
1. Go to Settings (CTRL + ALT + s) and select 'Plugins'.
2. Search for `EnvFile` and `.env files support` in the Marketplace
3. Install the plugins.
4. Restart IntelliJ.
![image](uploads/af2d9bca1d90417847d94f37b67436cc/image.png)

## Step 4: Configure run settings so environmental variables are used
1. Click on the dropdown box 'TabApplication' in the top right of IntelliJ.
2. Click on 'Edit Configuration'.
3. Check the 'Enable EnvFile' box.
4. Below the 'Enable EnvFile' box click on the '+' in the top left corner of the table. Click '.env file' and select the .env file from earlier. Make sure to apply these changes and press OK. \
![image](uploads/bd1d744dd624f7d0ca2120d3c37f4cab/image.png)
![image](uploads/716157d23e36ee66b3d2a744c19f10b5/image.png)

Now when using the run icon in the top right of the IDE your environmental variables should be used.

# Environment variables for running Gradle tests in Intellij
If you are having problems with running (gradle) tests (unit, integration, e2e) using intellij but they run fine in command line (assuming you have exported the environemnt variables) and running the main application works:
1. Go to `Run` at the top left of the screen
2. Go to `Edit Configurations...`
3. Click the dropdown for `Gradle`
4. Click on whichever configuration you are trying to run for your tests
5. Check the `Enable EnvFile` check box (As mentioned above)
6. Within the sub boxes, check the `Enable experimental integrations (e.g. Gradle) - may break any time!` checkbox
7. Make sure that you have added your .env file and enabled it as mentioned above.
![image](uploads/3c5e16ad2af86c9c488ce3ff5e515e67/image.png)