## Google Driver
1. [Google Developer Portal](https://console.developers.google.com/apis/credentials) | Create and Retrieve Google Oauth2 credentials
2. Enter `https://domain.com/auth/login/google/redirect`  as your redirect - **Make sure to replace with your own domain**

![image](https://user-images.githubusercontent.com/58806240/179366712-2544b752-bf76-4c2f-ac99-12f1199d87db.png)

3. Go to command-line and enter `nano /var/www/pterodactyl/.env`, paste in the following values at the bottom of the file
<br><br>`GOOGLE_CLIENT_ID=Enter ClientID`<br>
`GOOGLE_CLIENT_SECRET=Enter Client Secret`<br>
Save the file, and you're done.
