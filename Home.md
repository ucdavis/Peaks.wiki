Welcome to the Peaks wiki!

## DocuSign Setup Information

Get DocuSign working in the demo environment https://admindemo.docusign.com/ using the following steps. Once everything works you'll need to submit the application for review, pass, and then promote to production, where you'll have to redo the following steps with production keys and accounts.

1. Go to "API and Keys" and create an application.  We are using [JWT Authentication](https://developers.docusign.com/esign-rest-api/guides/authentication/oauth2-jsonwebtoken) so follow those guidelines and create an RSA Key Pair.  For "RedirectURIs" you can put any valid URL you want.

2. Make sure your sender/service account is in DocuSign, and if not then add them.

3. Get consent from the sender account. This only needs to be done once.  Login as the sender account and craft a url as described in step1 of the JWT instructions document.