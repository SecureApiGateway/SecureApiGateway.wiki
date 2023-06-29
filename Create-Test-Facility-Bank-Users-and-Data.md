## Introduction
SAPI-G provides a feature that lets you create your own set of `PSU` users (bank users) and their bank account data for test purposes.

The bank users are managed as identities in Identity Cloud (or IDM) and the bank accounts are managed by SAPI-G's `test-facility-bank` service component. Therefore, the users and their bank accounts are managed by different components in SAPI-G.

As such, you first need to create the user in Identity Cloud (or IDM) before pushing their bank account data to the `test-facility-bank`.

This specification defines the generic requirements needed to make an admin API call to push user bank accounts data. 
Following this specification, you will be able to build your own solution to push the user bank account data to the `test-facility-bank` for test purposes.

> **NOTE**: This feature supports the creation of several `PSU` users and their bank accounts with some limitations.

### Limitations
- The Admin API to push the users' bank account data is not public. It can only be reached from a container in the same cluster using the service name, protocol and port. 
    - For example, in the sandbox:
      `http://test-facility-bank:8080/admin/data/user`<br>

  See [Admin API](#admin-api) for further information.
- The API for pushing the user bank account data is not public and can only be reached from a container deployed in the same cluster and namespace as the `test-facility-bank` service.

## User bank accounts

A user bank account consists of a set of data representing the bank account, balances, transactions, and so on for the user and is a resource managed by the Bank.

### JSON payload specification versions

| SAPI-G release version | reference link                                                                                                     |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| v.1.0                  | [v.1.0](https://github.com/SecureApiGateway/secure-api-gateway-ob-uk-rs/blob/v1.0-dataAPI/DataAPI-payload-definition.md) |

The payload file name should be in the format: `<userName>.json` or, if the user's bank account data is split over multiple files, they should be named using the following format: `<userName>-<sequenceFileNumber>.json`. For example, `customerUserName-1.json`, `customerUserName-2.json`...`customerUserName-n.json`

## Example process in Identity Cloud
### Creating users
You should create the users manually in Identity Cloud:
1. Log in to the Identity Cloud Admin UI as an admin user.
1. Go to Identities > Manage and click the **+ New Alpha realm - User** button.
1. Enter details for the new user. The `Username` should match the username field value set in the user accounts data JSON file.

You could alternatively create users by importing them. See [Bulk import identities](https://backstage.forgerock.com/docs/idcloud/latest/identities/bulk-import-identities.html) for further information.

### Pushing user account data to the test-facility-bank
You can either use the [Admin API](#Admin-API) to push the data to the `test-facility-bank`, or the provided [shell script](shell-script).

#### Prerequisites
- You must have created the user in Identity Cloud before pushing the user's bank account data.
- You have access to a container deployed in the same cluster and namespace as `test-facility-bank`.
- You have prepared your user JSON payload files and they are named correctly, for example: `${userName}.json`. See [JSON payload specification versions](#JSON-payload-specification-versions) for further information on the required definition.

#### Admin API

| Request | endpoint                                                           | description                                             | Curl command                                                                                                                                                |
|---------|--------------------------------------------------------------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GET     | `http://test-facility-bank:8080/admin/data/user?userId=${user-id}` | API to export user account data by user ID              | curl -i --location --request GET "http://test-facility-bank:8080/admin/data/user?userId=${user-id}"                                                         |
| POST    | `http://test-facility-bank:8080/admin/data/user`                   | API to import user account data, using the json payload | curl -i --location --request POST "http://test-facility-bank:8080/admin/data/user" --header 'Content-Type: application/json' --data-binary "@userName.json" |
| PUT     | `http://test-facility-bank:8080/admin/data/user`                   | API to update user account data, using the json payload | curl -i --location --request PUT "http://test-facility-bank:8080/admin/data/user" --header 'Content-Type: application/json' --data-binary "@userName.json"  |
| DELETE  | `http://test-facility-bank:8080/admin/data/user?userId=${user-id}` | API to delete user account data by user ID              | curl -i --location --request DELETE "http://test-facility-bank:8080/admin/data/user?userId=${user-id}"                                                      |
<details>
<summary>Responses</summary>

```shell
HTTP/1.1 200
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 20 Jun 2023 10:15:11 GMT
```
```json
{
  "userName": "test",
  "userId": "53592193-ce56-4737-9bea-c0f9488bbeca",
  "party": {
    "PartyId": null,
    "PartyNumber": null,
    "PartyType": null,
    "Name": "0123456789",
    "FullLegalName": null,
    "LegalStructure": null,
    "BeneficialOwnership": null,
    "AccountRole": null,
    "EmailAddress": null,
    "Phone": null,
    "Mobile": null,
    "Relationships": null,
    "Address": null
  },
  "accountDatas": [
    {
      "account": {
        "AccountId": "509e2d5a-7967-479e-8851-6b845ca8cd44",
        "Status": null,
        "StatusUpdateDateTime": null,
        "Currency": "GBP",
        "AccountType": "Business",
        "AccountSubType": "CurrentAccount",
        "Description": null,
        "Nickname": "NICKNAME13",
        "OpeningDate": "2015-06-22T00:00:00.000Z",
        "MaturityDate": null,
        "SwitchStatus": null,
        "Account": [
          {
            "SchemeName": "UK.OBIE.SortCodeAccountNumber",
            "Identification": "01020312345678",
            "Name": "General Financial",
            "SecondaryIdentification": null
          }
        ],
        "Servicer": null
      },
      "balances": [
        {
          "AccountId": "509e2d5a-7967-479e-8851-6b845ca8cd44",
          "CreditDebitIndicator": "Credit",
          "Type": "InterimBooked",
          "DateTime": "2023-05-15T11:57:04.000Z",
          "Amount": {
            "Amount": "828.00",
            "Currency": "GBP"
          },
          "CreditLine": null
        }
      ],
      "product": null,
      "party": {
        "PartyId": "26437f67-5880-4b71-b164-45f148d00639",
        "PartyNumber": null,
        "PartyType": null,
        "Name": "0123456789",
        "FullLegalName": null,
        "LegalStructure": null,
        "BeneficialOwnership": null,
        "AccountRole": null,
        "EmailAddress": null,
        "Phone": null,
        "Mobile": null,
        "Relationships": null,
        "Address": null
      },
      "beneficiaries": [
        {
          "AccountId": "509e2d5a-7967-479e-8851-6b845ca8cd44",
          "BeneficiaryId": "a0446877-9899-4ff2-98cc-88c05b7419e3",
          "BeneficiaryType": null,
          "Reference": "BEN REF",
          "SupplementaryData": null,
          "CreditorAgent": null,
          "CreditorAccount": {
            "SchemeName": "UK.OBIE.SortCodeAccountNumber",
            "Identification": "010203123456789",
            "Name": "BEN REF",
            "SecondaryIdentification": null
          }
        }
      ],
      "directDebits": [
        {
          "AccountId": "509e2d5a-7967-479e-8851-6b845ca8cd44",
          "DirectDebitId": "ab069652-dbd0-4004-b5f6-43e444165c1b",
          "MandateIdentification": "dir deb identification",
          "DirectDebitStatusCode": "Active",
          "Name": "REASSURE",
          "PreviousPaymentDateTime": null,
          "Frequency": "UK.OBIE.NotKnown",
          "PreviousPaymentAmount": {
            "Amount": "0.00",
            "Currency": "GBP"
          }
        }
      ],
      "standingOrders": [
        {
          "AccountId": "509e2d5a-7967-479e-8851-6b845ca8cd44",
          "StandingOrderId": "012743d8-b91b-453d-841d-f287d922ecce",
          "Frequency": "IntrvlMnthDay:01:16",
          "Reference": "STAND reference",
          "FirstPaymentDateTime": "2023-07-16T00:00:00.000Z",
          "NextPaymentDateTime": "2023-08-16T00:00:00.000Z",
          "LastPaymentDateTime": null,
          "FinalPaymentDateTime": null,
          "NumberOfPayments": null,
          "StandingOrderStatusCode": "Active",
          "FirstPaymentAmount": {
            "Amount": "55.00",
            "Currency": "GBP"
          },
          "NextPaymentAmount": {
            "Amount": "55.00",
            "Currency": "GBP"
          },
          "LastPaymentAmount": null,
          "FinalPaymentAmount": {
            "Amount": "55.00",
            "Currency": "GBP"
          },
          "CreditorAgent": null,
          "CreditorAccount": {
            "SchemeName": "UK.OBIE.SortCodeAccountNumber",
            "Identification": "80053210344564",
            "Name": "CredName",
            "SecondaryIdentification": null
          },
          "SupplementaryData": null
        }
      ],
      "transactions": [
        {
          "AccountId": "509e2d5a-7967-479e-8851-6b845ca8cd44",
          "TransactionId": "ba21cd5d-f06b-46fc-bd42-3d36ffc11d6e",
          "TransactionReference": null,
          "StatementReference": null,
          "CreditDebitIndicator": "Debit",
          "Status": "Booked",
          "TransactionMutability": null,
          "BookingDateTime": "2023-01-08T00:00:00.000Z",
          "ValueDateTime": "2023-01-08T00:00:00.000Z",
          "TransactionInformation": "DEB",
          "AddressLine": null,
          "Amount": {
            "Amount": "11.00",
            "Currency": "GBP"
          },
          "ChargeAmount": null,
          "CurrencyExchange": null,
          "BankTransactionCode": {
            "Code": "IssuedCreditTransfers",
            "SubCode": "Charges"
          },
          "ProprietaryBankTransactionCode": {
            "Code": "PAY",
            "Issuer": "LBG"
          },
          "Balance": {
            "CreditDebitIndicator": "Credit",
            "Type": "InterimBooked",
            "Amount": {
              "Amount": "828.00",
              "Currency": "GBP"
            }
          },
          "MerchantDetails": null,
          "CreditorAgent": null,
          "CreditorAccount": null,
          "DebtorAgent": null,
          "DebtorAccount": null,
          "CardInstrument": null,
          "SupplementaryData": null
        }
      ],
      "statements": [],
      "scheduledPayments": [],
      "offers": []
    }
  ]
}
```
</details>
<details>
<summary>Errors</summary>
The API will return a 404 response if the user does not exist in Identity Cloud and will reject the data creation for the user specified in the file.

```shell
HTTP/1.1 404
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 14 Jun 2023 15:29:56 GMT
```
```json
{
  "Code": "NOT_FOUND",
  "Id": null,
  "Message": "Not Found",
  "Errors": [
    {
      "ErrorCode": null,
      "Message": "404 Not Found: [{ \"error\":\"User details not found\"}]",
      "Path": null,
      "Url": null
    }
  ]
}
```
</details>

#### Shell script
To help with the process of pushing user account data to the `test-facility-bank`, you can use the provided shell script.

This script:
    - Expects a folder named `ingest` with the user account data JSON files.
    - Creates a folder named `ingested` with the output of each request for each user.
    - Pushes all files related to the user(s) specified in the <user list> parameter at runtime.
    - Catches the error response.
    - Writes a response per `POST` request in a file in the `ingested` folder.

To use this script:

1. Copy the shell script to the container with the `ingest` folder that contains the users' bank account data JSON files and name it `pushUserData.sh`.
1. Make this script executable: `chmod +x pushUserData.sh`
1. Run the script.

**Usage**
```shell
./pushUserData.sh -h
Usage: ./pushUserData.sh '<user list>'
Example: ./pushUserData.sh 'userName1 userName2'
The 'username' can't have spaces
```

**pushUserData shell script**
```shell
#!/bin/bash

#########################################################################################################
# This script has been defined to be used internally to create the customer user account data in SAPI-G
# Needs to be run inside of a container
#########################################################################################################

# Internal service name in kubernetes cluster
DOMAIN=test-facility-bank:8080
# Protocol scheme to reach the service
SCHEME=http
# Folder where lives the user account data files to be ingested
USER_DATA_DIR=ingest
# Folder to store the response of ingested user account data files
USER_DATA_RESPONSES_DIR=ingested
# exit method
exitError () {
    # -e flag enables the interpretation of backslash escapes  to use '\n' for new lines
    echo -e $1
    exit 1
}

# catch -h or --help to show usage
if [ $# -eq 0 ] || [[ $@ == *"-h"* ]] || [[ $@ == *"--help"* ]]
  then
    exitError "Usage: ./pushUserData.sh '<user list>'\nExample: ./pushUserData.sh 'userName1 userName2'\nThe 'username' can't have spaces"
fi

# list of users passed as parameter list, user to find the user account data json files stored in $USER_DATA_DIR
users=("$@")

# Start point
# user account data push iteration
for user in $users; do
    echo -e "\nPushing $user user data to $DOMAIN \n"
    echo -e "Deleting user data for $user \n"
    HTTP_CODE=$(curl --write-out "%{http_code}\n" -i -X DELETE "$SCHEME://$DOMAIN/admin/data/user?userId=$user" --output /dev/null --silent)

    echo "Http response to delete: $HTTP_CODE"
    if [ $HTTP_CODE -eq 200 ]; then
        echo "Successfully deleted $user's data"
    else
        exitError "Failed to delete $user's data. Response was $HTTP_CODE"
    fi

    files=$(find $USER_DATA_DIR -type f -name "$user*")

    if [[ -z ${files} ]]; then
        exitError "No files found for $user"
    fi

    echo -e "Found data files for $user; \n$files"

    if [ ! -d "$USER_DATA_RESPONSES_DIR" ]; then
        mkdir -p "$USER_DATA_RESPONSES_DIR"
        echo "Directory '$USER_DATA_RESPONSES_DIR' to store the responses created."
    else
        echo "Directory '$USER_DATA_RESPONSES_DIR' to store the responses already exists."
    fi

    for file in $files; do
        # Push data for user
        echo -e "\nPush data for $file\n"
        HTTP_CODE_CREATION=$(curl --write-out "%{http_code}\n" -i --location --request POST "$SCHEME://$DOMAIN/admin/data/user" \
        --header 'Content-Type: application/json' \
        --data-binary "@$file" \
        -o $USER_DATA_RESPONSES_DIR/$user-data-creation-response.json)

        if [ $HTTP_CODE_CREATION -ne 200 ]; then
            echo -e "Failed to create $user's data, reason $HTTP_CODE_CREATION\n"
            cat $USER_DATA_RESPONSES_DIR/$user-data-creation-response.json
            echo -e "\n"
            break
        fi
    done

    if [ $HTTP_CODE_CREATION -eq 200 ]; then
        echo -e "Data pushed for user: $user to $DOMAIN \n"
    fi
done
```
