Now let's actually perform the query, we'll grab 5 ExampleAttachments and set a condition to ensure that the records we retrieve have the S3Id field set:

SalesforceMagic provides

```csharp
var attachments = client.Query<ExampleAttachments>(x => x.S3Id != null, limit: 5);
```

Let's also go over the use of CRUD operations using both the SOAP and Bulk apis.
First let's create a list of objects we can use.

```csharp
vAttachment[] attachments = new []
{
    new vAttachment
    {
        FileName = "Test.pdf",
        S3Id = "123456789"
    },
    new vAttachment
    {
        FileName = "Test-2.pdf",
        S3Id = "abcdefghij"
    },
    ...
}
```

SOAP API: Using the SOAP api for CRUD operations is very simple. It can easily deal with individual sObjects or an array.

```csharp
SalesforceResponse response = client.PerformCrudOperation(attachments, CrudOperations.Insert);
```
