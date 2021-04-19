## Index:
### RDSClient
1. [account_attributes](#account_attributes)
2. [db_instances](#db_instances)


### account_attributes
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
### db_instances
```python
class RDSclient:
    ...
    def db_instances(self):
    ...
```
```
{
  "DBInstances": [
    {
      "DBInstanceIdentifier": "mysql-db-project",
      "DBInstanceClass": "db.t2.micro",
      "Engine": "mysql",
      "DBInstanceStatus": "available",
      "MasterUsername": "main",
      "Endpoint": {
        "Address": "mysql-db-project.cdhhgwq9y0ar.us-east-2.rds.amazonaws.com",
        "Port": 3306,
        "HostedZoneId": "Z2XHWR1WZ565X2"
      },
      "AllocatedStorage": 20,
      "InstanceCreateTime": "2021-01-30 13:19:02.833000+00:00",
      "PreferredBackupWindow": "05:47-06:17",
      "BackupRetentionPeriod": 7,
      "DBSecurityGroups": [],
      "VpcSecurityGroups": [
        {
          "VpcSecurityGroupId": "sg-8a1fccfa",
          "Status": "active"
        }
      ],
      "DBParameterGroups": [
        {
          "DBParameterGroupName": "default.mysql8.0",
          "ParameterApplyStatus": "in-sync"
        }
      ],
      "AvailabilityZone": "us-east-2a",
      "DBSubnetGroup": {
        "DBSubnetGroupName": "default-vpc-859b22ee",
        "DBSubnetGroupDescription": "Created from the RDS Management Console",
        "VpcId": "vpc-859b22ee",
        "SubnetGroupStatus": "Complete",
        "Subnets": [
          {
            "SubnetIdentifier": "subnet-9f2167d3",
            "SubnetAvailabilityZone": {
              "Name": "us-east-2c"
            },
            "SubnetOutpost": {},
            "SubnetStatus": "Active"
          },
          {
            "SubnetIdentifier": "subnet-1f9b8465",
            "SubnetAvailabilityZone": {
              "Name": "us-east-2b"
            },
            "SubnetOutpost": {},
            "SubnetStatus": "Active"
          },
          {
            "SubnetIdentifier": "subnet-db7cddb0",
            "SubnetAvailabilityZone": {
              "Name": "us-east-2a"
            },
            "SubnetOutpost": {},
            "SubnetStatus": "Active"
          }
        ]
      },
      "PreferredMaintenanceWindow": "sat:08:25-sat:08:55",
      "PendingModifiedValues": {},
      "LatestRestorableTime": "2021-04-19 14:40:00+00:00",
      "MultiAZ": false,
      "EngineVersion": "8.0.21",
      "AutoMinorVersionUpgrade": true,
      "ReadReplicaDBInstanceIdentifiers": [],
      "LicenseModel": "general-public-license",
      "OptionGroupMemberships": [
        {
          "OptionGroupName": "default:mysql-8-0",
          "Status": "in-sync"
        }
      ],
      "PubliclyAccessible": true,
      "StorageType": "gp2",
      "DbInstancePort": 0,
      "StorageEncrypted": false,
      "DbiResourceId": "db-Y76ENLFPARU2D4HY4FAE47YE5E",
      "CACertificateIdentifier": "rds-ca-2019",
      "DomainMemberships": [],
      "CopyTagsToSnapshot": true,
      "MonitoringInterval": 0,
      "DBInstanceArn": "arn:aws:rds:us-east-2:937543116659:db:mysql-db-project",
      "IAMDatabaseAuthenticationEnabled": false,
      "PerformanceInsightsEnabled": false,
      "DeletionProtection": false,
      "AssociatedRoles": [],
      "TagList": [],
      "CustomerOwnedIpEnabled": false
    }
  ],
  "ResponseMetadata": {
    "RequestId": "49b7d70e-e824-4268-8175-f3dcea49d1f9",
    "HTTPStatusCode": 200,
    "HTTPHeaders": {
      "x-amzn-requestid": "49b7d70e-e824-4268-8175-f3dcea49d1f9",
      "content-type": "text/xml",
      "content-length": "4638",
      "vary": "accept-encoding",
      "date": "Mon, 19 Apr 2021 14:42:25 GMT"
    },
    "RetryAttempts": 0
  }
}
```