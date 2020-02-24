|Column|Type
|---------------|----------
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
|Message|String|The message, eg. Zip changed from "22222" to "33333"|
