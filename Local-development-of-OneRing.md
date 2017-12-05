## Authentication

A key piece of OneRing is that it uses Active Directory (AD) for authentication and authorization. However, this means there are particularities about local development that "usual" web dev lacks.

### Setting up an App Registration in AD to allow local development

Within Azure Active Directory, apps must be registered with a particular AD tenant in order for that AD tenant to know where to send the user after the user has logged in. The app in turn then must have it's app registration ID and secret key around to securely communicate with the AD.

What this means is that you'll need two different different app registrations and thus a different ID/secret pair for each registration. When you want to develop locally, you configure your local app to use the ID/secret pair for the localhost app registration, while when you deploy you'll have the app use the production ID/secret pair.

For onering, this means I keep two separate `appsettings.json` files,  one with the  ID/secret pair for local development and one with the ID/secret pair for the production deployment.