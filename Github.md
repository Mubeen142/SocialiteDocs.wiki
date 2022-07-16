## Github Driver
1. [Create Oauth Application](https://github.com/settings/developers) | Create and Retrieve Github Oauth2 credentials
2. Enter `https://domain.com/auth/login/github/redirect`  as your redirect - **Make sure to replace with your own domain**

![image](https://user-images.githubusercontent.com/58806240/179366924-ae3df1f0-4fb4-48dc-94aa-eb3a6e2e2e87.png)

3. Go to command-line and enter `nano /var/www/pterodactyl/.env`, paste in the following values at the bottom of the file
<br><br>`GITHUB_CLIENT_ID=Enter ClientID`<br>
`GITHUB_CLIENT_SECRET=Enter Client Secret`<br>
Save the file, and you're done.
