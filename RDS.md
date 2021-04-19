```python
class RDSClient:
...
    def account_attributes(self):
    ...
```

```
{
  "AccountQuotas": [
    {
      "AccountQuotaName": "DBInstances",
      "Used": 1,
      "Max": 40
    },
    {
      "AccountQuotaName": "ReservedDBInstances",
      "Used": 0,
      "Max": 40
    },
    {
      "AccountQuotaName": "AllocatedStorage",
      "Used": 20,
      "Max": 100000
    },
    {
      "AccountQuotaName": "DBSecurityGroups",
      "Used": 0,
      "Max": 25
    },
    {
      "AccountQuotaName": "AuthorizationsPerDBSecurityGroup",
      "Used": 0,
      "Max": 20
    },
    {
      "AccountQuotaName": "DBParameterGroups",
      "Used": 0,
      "Max": 50
    },
    {
      "AccountQuotaName": "ManualSnapshots",
      "Used": 0,
      "Max": 100
    },
    {
      "AccountQuotaName": "ManualClusterSnapshots",
      "Used": 0,
      "Max": 100
    },
    {
      "AccountQuotaName": "EventSubscriptions",
      "Used": 0,
      "Max": 20
    },
    {
      "AccountQuotaName": "DBSubnetGroups",
      "Used": 1,
      "Max": 50
    },
    {
      "AccountQuotaName": "OptionGroups",
      "Used": 0,
      "Max": 20
    },
    {
      "AccountQuotaName": "SubnetsPerDBSubnetGroup",
      "Used": 3,
      "Max": 20
    },
    {
      "AccountQuotaName": "ReadReplicasPerMaster",
      "Used": 0,
      "Max": 5
    },
    {
      "AccountQuotaName": "DBInstanceRoles",
      "Used": 0,
      "Max": 5
    },
    {
      "AccountQuotaName": "DBClusters",
      "Used": 0,
      "Max": 40
    },
    {
      "AccountQuotaName": "DBClusterParameterGroups",
      "Used": 0,
      "Max": 50
    },
    {
      "AccountQuotaName": "CustomEndpointsPerDBCluster",
      "Used": 0,
      "Max": 5
    },
    {
      "AccountQuotaName": "DBClusterRoles",
      "Used": 0,
      "Max": 5
    }
  ],
  "ResponseMetadata": {
    "RequestId": "dd7a1bed-829d-42f2-9597-c2321f9bfaa2",
    "HTTPStatusCode": 200,
    "HTTPHeaders": {
      "x-amzn-requestid": "dd7a1bed-829d-42f2-9597-c2321f9bfaa2",
      "content-type": "text/xml",
      "content-length": "3084",
      "vary": "accept-encoding",
      "date": "Mon, 19 Apr 2021 14:25:04 GMT"
    },
    "RetryAttempts": 0
  }
}
```