1. Create a .env.local in the root directory
2. Create multiple environment variables in the .env.local to be passed in the Oauth.js
3. The naming of the  environment variables to be passed are 
``` 
 REACT_APP_CONCTR_APP_API_ID = yourConctrApiKey
 REACT_APP_GOOGLE_OAUTH_API_ID =  yourGoogleOauthApiKey
 REACT_APP_OAUTH_CLIENT_ID = yourGoogleClientId
 REACT_APP_API_URL = https://api.staging.conctr.com/
```
4. Use the Conctr api key that you have received from conctr for REACT_APP_CONCTR_APP_API_ID
5. Open https://developers.google.com/identity/protocols/OAuth2 
6. Open https://console.developers.google.com/apis/dashboard 
7. Sign into google developers console
8. Obtain OAuth 2.0 credentials from the Google API Console via the dashboard
9. Get a unique google api key and a google client ID  
10. Copy the Google Api and Google Oauth client ID from the developers dashboard and paste it in where the place 
 holder was in the .env.local file
11. When all testing is done create a .env.production file in the root directory and repeat the previous steps before deploying
