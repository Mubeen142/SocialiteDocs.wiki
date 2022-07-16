## WHMCS Driver
1. Create and Retrieve WHMCS Oauth2 credentials
2. Enter `https://domain.com/auth/login/whmcs/redirect`  as your redirect - **Make sure to replace with your own domain**
3. Go to command-line and enter `nano /var/www/pterodactyl/.env`, paste in the following values at the bottom of the file
<br><br>`WHMCS_CLIENT_ID=Enter ClientID`<br>
`WHMCS_CLIENT_SECRET=Enter Client Secret`<br>
`WHMCS_URL=https://example.com`<br>
Save the file, and you're done.
