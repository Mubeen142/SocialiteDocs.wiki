# Discord Driver

1. Go to Discord [Developer Portal](https://discord.com/developers/applications) 

2. Click on "New Application" and enter an Application Name and click save

3. Now open the newly made application, and go to the Oauth2 section like in the screenshot below

![image](https://user-images.githubusercontent.com/58806240/179364587-db74a265-55ff-4fc0-b6bf-1de1719eab24.png)

4. Add a new Redirect URL and enter the following url to redirect to `https://domain.com/auth/login/discord/redirect` replace with your domain

5. Click Save and Copy your Client ID, to see your Client Secret, you must click on "Reset Secret"

6. Go to command-line and enter `nano /var/www/pterodactyl/.env`, paste in the following values at the bottom of the file
<br><br>`DISCORD_CLIENT_ID= Enter ClientID`<br>
`DISCORD_CLIENT_SECRET= Enter Client Secret`<br>
Save the file, and you're done.
