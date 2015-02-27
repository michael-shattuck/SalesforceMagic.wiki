Start by setting up the configuration and Salesforce client:

```csharp
public void Main()
{
    var config = new SalesforceConfig
    {
        Environment = "", // This can be used to differentiate between multiple environments
        Username = "salesforceUsername",
        Password = "salesforcePassword",
        SecurityToken = "securityToken",
        IsSandbox = true
    }

    using (SalesforceClient client = new SalesforceClient(config))
    {
        // Salesforce logic
    }     
}
```

Let's grab the session id:

```csharp
string sessionId = client.GetSessionId();
```

We can use the session id if we want, but the method automatically uses the last session id retrieved as long as it is not stale.

Now let's set up the classes that we'll use to query/push data.
[Setting up DTOs](https://github.com/clamidity/SalesforceMagic/wiki/Setting-up-DTOs)