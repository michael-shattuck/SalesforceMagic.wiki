### Currently Implemented Features ###
* Dynamic SOQL query generation based on generic type interpretation
* Expression and predicate visitation allowing users to create both simple and complicated where conditions using powerful lambda expressions.
* SOAP Login and Session ID Retrieval
* SOAP Query based on generic types.
* Re-implementable storage for reusing session details.


BULK API: Interaction with the bulk api is slightly different. In order to use the bulk api you'll need to start a data load job:

```csharp
JobInfo jobInfo = client.CreateBulkJob<vAttachment>(new JobConfig
{
    ConcurrencyMode = ConcurrencyMode.Parallel,
    Operation = BulkOperations.Insert
});
```

Starting a job will return a JobInfo object:

```csharp
public class JobInfo
{
    public string Id { get; set; }
    public string Operation { get; set; }
    public string Object { get; set; }
    public string CreatedById { get; set; }
    public DateTime CreatedDate { get; set; }
    public JobState State { get; set; }
    public ConcurrencyMode ConcurrencyMode { get; set; }
    public string ContentType { get; set; }
    public int NumberBatchedQueued { get; set; }
    public int NumberBatchedInProgress { get; set; }
    public int NumberBatchedCompleted { get; set; }
    public int NumberBatchedFailed { get; set; }
    public int NumberBatchedTotal { get; set; }
    public int NumberBatchedProcessed { get; set; }
    public int NumberRetries { get; set; }
    public string ApiVersion { get; set; }
}
```

The most important part of the object is the Id. This is used to add batches to the job:

```csharp
BatchInfo batchInfo = client.AddBatch(attachments, jobInfo.Id);
```

This will queue a batch operation in the specified job. It returns a BatchInfo object:

```csharp
public class BatchInfo
{
    public string Id { get; set; }
    public string JobId { get; set; }
    public string State { get; set; }
    public DateTime CreatedDate { get; set; }
    public int NumberRecordsProcessed { get; set; }
}
```

Once you have added the necessary batches to the job you will need to close it:

```csharp
SalesforceResponse jobCloseResponse = client.CloseBulkJob(jobInfo.Id);
```

That's it! This will return an IEnumerable of 5 vAttachment objects. You can add more fields, remove fields, add more complex conditions. The sky is the limit!
