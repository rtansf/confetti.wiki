|Column|Type
|---------------|----------|
|BeneficialOwnerFirstName|String|
|BeneficialOwnerMiddleName|String|
|BeneficialOwnerLastName|String|
|BeneficialOwnerTitle|String|
|BeneficialOwnerHomeAddress|String|
|BeneficialOwnerCity|String|
|BeneficialOwnerState|String|
|BeneficialOwnerZip|String|
|BeneficialOwnerPhone|String|
|BeneficialOwnerSSN|String|
|BeneficialOwnerDOB|Date|
|AttesterCheckbox|Boolean|
|AttesterName|String|
|AttesterTitle|String|
|AttesterDateAndTime|Timestamp|

```
"business" : {
   "name"    : { "value" : "ACME Company", status" : "pass" },
   "address" : { "value" : "123 Main Street", "status" : "pass" }, 
   "city"    : { "value" : "Oakland", "status" : "pass" },
   "state"   : { "value" : "CA", "status" : "pass" }, 
   "zip"     : { "value" : "94123", "status" : "conditional" },
   "ein"     : { "value" : "x394s", "status" : "fail" }
}

"proprietor_officer" : {
   "name"    : { "value" : "John Smith", status" : "pass" },
   "address" : { "value" : "789 Main Street", "status" : "pass" }, 
   "city"    : { "value" : "Oakland", "status" : "pass" },
   "state"   : { "value" : "CA", "status" : "pass" }, 
   "zip"     : { "value" : "94123", "status" : "pass" },
   "ssn"     : { "value" : "928394040", "status" : "fail" },
   "dob"     : { "value" : "1976-02-12", "status" : "pass" }
}

"beneficial_owner" : {
   "name"    : { "value" : "Richard Connors", status" : "pass" },
   "address" : { "value" : "384 Main Street", "status" : "pass" }, 
   "city"    : { "value" : "Oakland", "status" : "pass" },
   "state"   : { "value" : "CA", "status" : "pass" }, 
   "zip"     : { "value" : "94123", "status" : "pass" },
   "ssn"     : { "value" : "128372040", "status" : "pass" },
   "dob"     : { "value" : "1979-09-23", "status" : "pass" }
}

```

|Column|Type|Comment|
|------|---------|-------|
|User|String|The email of user|
|Timestamp|DateTime|The time of the operation|
|Token|String|The token of the entity|
|Type|String|The message type, eg. KYB, Business|
|MessageTitle|String|e.g. Zip Updated|
|Message|String|e.g. Changed from "22222" to "33333"|
|Note|String|e.g. Result of an earlier typo|


```
{
   "created_time" : <timestamp string>,
   "last_modified_time" : <timestamp string>,
   "token" : <string>,
   "business_token" : <string>,
   "reference_id" : <string>,
   "results" : [
        {
            "component" : <one of BUSINESS,PROPRIETOR,B_OWNER_1, ... B_OWNER4>,
            "result" : {
                 "status" : <one of SUCCESS, FAILURE, PENDING>,
                 "codes" : [<string>,...]
            }
        }, ...
    ]
}
```

|Column|Type|Description|
|---------------|----------|----------|
|id|Long|System-generated sequence|
|cardholder_token|String|Cardholde token|
|check_type|String|One of 'business', 'proprietor_officer', 'beneficial_owner_<1..4>|