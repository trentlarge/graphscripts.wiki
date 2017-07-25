up vote
0
down vote
accepted
I have figured out how to do this. The proposed solution just returns the details of the user from the Microsoft Graph instead of the inbox count.

Create function and app.
Create a new azure function app.
Add a javascript web hook.
Create a Microsoft Application Registration here.
Generate a new password in the application registration and save the password.
Generate a Web platform and set the redirect url to https://.azurewebsites.net/.auth/login/aad/callback.
Add any needed Delegated permissions (Mail.Read).
Setup Azure App Service Authentication for the Azure Function App.
Turn on Authentication for the Azure Function App (Platform Features -> Authentication/Authorization).
Set the "Action to take when request is not authenticated" to "Log in with Azure Active Directory".
Set the Active Directory Authentication settings to 'Advanced'.
Set the Client ID to the Application Id created in Step 3.
Set the Client Secret to the password generated in Step 4.
Leave the Issuer Url and Allowed Token Audiences blank.
Set the Azure Function Authorization Level to Anonymous (Click Function -> Integrate).
Add the following code to your function:
var request = require('request');

module.exports = function (context, req) {
    var parameters = {
        grant_type: 'urn:ietf:params:oauth:grant-type:jwt-bearer',
        client_id: process.env.WEBSITE_AUTH_CLIENT_ID,
        client_secret: process.env.WEBSITE_AUTH_CLIENT_SECRET,
        assertion: req.headers['x-ms-token-aad-id-token'],
        resource: 'https://graph.microsoft.com',
        requested_token_use: 'on_behalf_of'
    };
    var tenant = req.headers['x-ms-client-principal-name'].replace(/.*@/, "");
    request.post('https://login.microsoftonline.com/'+tenant+'/oauth2/token', {form: parameters}, function (aadErr, aadResponse, aadMsg) {
        var msgJson = JSON.parse(aadMsg);
        request.get('https://graph.microsoft.com/v1.0/me/', {'auth': {'bearer': msgJson.access_token}}, function (err, response, msg) {
            context.res = {
                body: msg
            };
            context.done();
        });
    });
};
Add the 'request' npm package to your solution.

Go to https://yourfunctionname.scm.azurewebsites.net/dev/wwwroot/
Add a package.json file to the wwwroot folder and add a dependency to request.
Add the following to your package.json:
{ "name": "yourfunctionname", "version": "0.0.1", "dependencies": { "request": ">=2.81.0" } }

Use the console (button on the left second from the bottom) and run:
npm install
Test your function.
Navigate to your function.
You should be prompted to log in.
Use any active directory account from any tenant.
You should also be prompted to provide your consent.
After that you should see the information about the user you logged in as from the Microsoft Graph served in the response.
