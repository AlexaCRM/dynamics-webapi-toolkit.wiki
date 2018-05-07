On this page you can find a few samples of code using this toolkit.

# Including Composer autoloader

Before you start using this library, you need to install it via Composer and include the generated autoloader into your application.

```php
require_once 'vendor/autoload.php';
```

# Creating the client instance

The library exposes a public API which includes an IOrganizationService-compatible Client. There are a few options to create a new instance of the client.

## Use `ClientFactory`

`ClientFactory` provides a simple way to instantiate a new `Client` with all dependencies in place. As Dynamics 365 (online) is currently the only supported type of deployment, `ClientFactory` contains only one static method, `ClientFactory::createOnlineClient`. For IFD and On-Premises support please refer to Roadmap.

The minimal set of values you need to connect to Dynamics 365 Online is as follows:

- Organization URI, e.g. `https://contoso.crm.dynamics.com`
- Application ID - identifies the Azure AD application registration associated with your Dynamics 365 organization
- Application Secret - a password generated in Settings / API Access / Keys section of your Azure AD application registration

Read [this article](http://www.wrapcode.com/server-authentication-dynamics-crm/) ([archive](http://archive.is/VYu4M)) to understand how to register a new app in Azure Active Directory and associate it with an application user in Dynamics 365.

Once you have all three items, it's time to create a new client:

```php
$client = \AlexaCRM\WebAPI\ClientFactory::createOnlineClient(
    'https://contoso.crm.dynamics.com',
    '00000000-0000-0000-0000-000000000000',
    'Application Secret'
);
```

The library follows the lazy initialization pattern and doesn't actually validate the connection at client initialization time. To see how to handle errors, see below.