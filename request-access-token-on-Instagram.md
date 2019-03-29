request access-token on Instagram

1- Login with main IG account

2- Access https://www.instagram.com/developer/

3- Select manage clients

4- uncheck Disable implicit OAuth: on the security tab

5- type on the browser:

https://api.instagram.com/oauth/authorize/?client_id=[INSTAGRAM_CLIENT_ID]&redirect_uri=http://localhost:3003/users/auth/instagram/callback&response_type=token

6- Login with the desired acc

7- get access token from url