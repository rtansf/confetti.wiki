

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
"cardholder_token" : "xxxxxxx",
"attester_name" : "xxxxxx",
"attester_title" : "xxxxxxx", 
"attestation_date" : "2020-03-02 12:03:22",
"business" : {
   "name"    : { "value" : "ACME Company", status" : "pass" },
   "address" : { "value" : "123 Main Street", "status" : "pass" }, 
   "city"    : { "value" : "Oakland", "status" : "pass" },
   "state"   : { "value" : "CA", "status" : "pass" }, 
   "zip"     : { "value" : "94123", "status" : "conditional" },
   "ein"     : { "value" : "x394s", "status" : "fail" },
   "ofac"    : { "value" : "yes", "status" : "fail" }
}

"proprietor_officer" : {
   "name"    : { "value" : "John Smith", status" : "pass" },
   "address" : { "value" : "789 Main Street", "status" : "pass" }, 
   "city"    : { "value" : "Oakland", "status" : "pass" },
   "state"   : { "value" : "CA", "status" : "pass" }, 
   "zip"     : { "value" : "94123", "status" : "pass" },
   "ssn"     : { "value" : "928394040", "status" : "fail" },
   "dob"     : { "value" : "1976-02-12", "status" : "pass" },
   "ofac"    : { "value" : "yes", "status" : "fail" }
}

"beneficial_owner_<n>" : {
   "name"    : { "value" : "Richard Connors", status" : "pass" },
   "address" : { "value" : "384 Main Street", "status" : "pass" }, 
   "city"    : { "value" : "Oakland", "status" : "pass" },
   "state"   : { "value" : "CA", "status" : "pass" }, 
   "zip"     : { "value" : "94123", "status" : "pass" },
   "ssn"     : { "value" : "128372040", "status" : "pass" },
   "dob"     : { "value" : "1979-09-23", "status" : "pass" },
   "ofac"    : { "value" : "yes", "status" : "fail" }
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
   "results" : [
        {
            "component" : <one of BUSINESS,PROPRIETOR,B_OWNER_1, ... B_OWNER4>,
            "reference_id" : <string>,
            "result" : {
                 "status" : <one of SUCCESS, FAILURE, PENDING>,  // maps to Alloy outcome
                 "codes" : [<string>,...] // maps to Alloy outcome reasons
            }
        }, ...
    ]
}
```

**business_identity_check**

|Column|Type|Description|
|------|----|-----------|
|id|Long|System-generated sequence|
|cardholderToken|String|Cardholder token|
|checkType|String|One of 'business', 'proprietor_officer', 'beneficial_owner_<1..4>|
|checkName|String|e.g. 'business', 'address', 'ein'|
|checkValue|String|The value associated with checkName|
|checkStatus|String|One of 'pass', 'fail' or 'conditional'|
|createdTime|Timestamp|Timestamp of row insertion|
|lastModifiedTime|Timestamp|Timestamp of row update|

Example of a table with rows for the business and beneficial owner components are shown below:
|id|cardholderToken|checkType|checkName|checkValue|checkStatus|createdTime|lastModifiedTime|
|--|---------------|---------|---------|----------|-----------|----------|----------------|
|1 | xyz123456|business  |name      |Acme Co    | pass |2020-03-02 11:00:00|null|
|2 | xyz123456|business  |address   |123 Main St| pass |2020-03-02 11:00:00|null|
|3 | xyz123456|business  |city      |Oakland    | pass |2020-03-02 11:00:00|null|
|4 | xyz123456|business  |state     |CA         | pass |2020-03-02 11:00:00|null|
|5 | xyz123456|business  |zip       |94123      | pass |2020-03-02 11:00:00|null|
|6 | xyz123456|business  |ein       |x394s      | fail |2020-03-02 11:00:00|null|
|7 | xyz123456|business  |ofac      |no      | pass      |2020-03-02 11:00:00|null|
|8 | xyz123456|beneficial_owner_1|name    |R Connors| pass|2020-03-02 11:00:00|null|
|9 | xyz123456|beneficial_owner_1|address |235 Main | pass|2020-03-02 11:00:00|null|
|10 | xyz123456|beneficial_owner_1|city    |Oakland| pass|2020-03-02 11:00:00|null|
|11 | xyz123456|beneficial_owner_1|state   |CA| pass|2020-03-02 11:00:00|null|
|12 | xyz123456|beneficial_owner_1|zip     |94123| pass|2020-03-02 11:00:00|null|
|13 | xyz123456|beneficial_owner_1|ssn     |xxxxx| conditional|2020-03-02 11:00:00|null|
|14 | xyz123456|beneficial_owner_1|dob     |2000-01-23| pass|2020-03-02 11:00:00|null|
|15 | xyz123456|beneficial_owner_1|ofac    |yes| fail|2020-03-02 11:00:00|null|
