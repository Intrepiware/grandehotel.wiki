How to set up a new API authentication for a script.

1. Log into the okta dashboard: https://dev-566527.okta.com/
2. Create a user to associate with the application. Note: this step isn't really necessary, but it's nice to have a person attached to the application.
   i. In the top menu, Click Users > People
   ii. Click "Add Person"
   iii. Complete the New Person form and click "Submit"

3. Create the application:
   a. In the top menu, click "Applications"
   b. Click "Add Application"
   c. Select "Service: Machine-to-Machine"
   d. Name the service "[Firstname] [Lastname] - API application"
   e. Upon creating the service, you should get a Client ID and Client secret. Copy those, you'll need them later.
4. Associate the user you created in step 2 and the API application in the "Users" menu.
5. In Postman, create a request to https://dev-566527.okta.com/oauth2/default/v1/token. 
   a. In the "Authorization" panel, change the type to "Basic Auth". Put the Client ID and Client Secret as the username and password (respectively)
   b. In the "Headers" tab, add Accept: application/json and Content-Type: application/x-www-form-urlencoded
   c. In the "Body" tab, check that the `x-www-form-urlencoded` radio is selected. Add parameters grant_type: client_credentials and scope: access_token.
   d. Submit the request. You should get an access token in the response. Copy the value of the "access_token" property.
6. Finally, make a request to https://localhost:44394/Rooms/Protected. In the "Headers" tab, add Authorization: Bearer [token copied from step 5d]. The request should return "You found me"