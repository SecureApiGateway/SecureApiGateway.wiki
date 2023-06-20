## Introduction
Secure API Gateway provides a feature to create your own set of `psu` users (bank users) and the related bank accounts data for those bank users,
so that the customer can create his own users and bank account data for test purposes.

The bank users are managed as entities by the Identity Cloud Platform to offer user-managed access to unified control point for authentication and authorizing to access their digital data.

The user bank accounts data are managed by the Secure API Gateway `test-facility-bank` service component.

Therefore, the users and the user bank accounts data are manage by different components in Secure API Gateway.

So that the user needs to be created first in the Identity Cloud Platform, before push their related bank accounts data to be created on the `test-facility-bank`.

> The feature supports the creation of several `PSU` users with their several related bank accounts data with some limitations

Following this specification, the customer will be able to build his own solution to push the user bank accounts data to `test-facility-bank` for test purposes.

### :warning: Limitations
This specification defines the generic requisites to make an admin API call to push user bank accounts data. 
Following this specification the customer can create his own solution to push his own user bank accounts, knowing the below:
- The admin API to push the user bank accounts data is not public and only from a container in the same cluster can be reached it.
    - Reach it using the service name, protocol and port, in the sandbox will be `test-facility-bank`
        - Example: `http://test-facility-bank:8080/admin/data/user` [:eyes: see admin api](#admin-api) 
- The process to push the user bank accounts data to `test-facility-bank` service must be run inside the cluster, in a container.

## User bank accounts json payload definition
The user bank accounts data must be provided as json payload, one or more per user.
To use the provided shell script ([you can find it here](#extras)), the payload file name must follow the pattern `<userName>.json` (ex. `customerUserName.json`) or when the user accounts data is split it up in few files `<userName>-<sequenceFileNumber>.json` (ex. `customerUserName-1.json`, `customerUserName-2.json`...`customerUserName-n.json`)

```json
{
  "userName": "customerUserName",
  "accountDatas": [
    {
      "account": {},
      "party": {},
      "balances": [],
      "product": {},
      "beneficiaries": [],
      "directDebits": [],
      "standingOrders": [],
      "transactions": [],
      "statements": [],
      "scheduledPayments": [],
      "offers": []
    }
  ]
}
```


| account Data dictionary | Field               | References                                                                                                                                                                                                                                                                                   |
|-------------------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| OBAccount6              | `account`           | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Accounts.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Accounts.html#data-dictionary)                     | 
| OBParty2                | `party`             | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Parties.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Parties.html#data-dictionary)                       |
| OBCashBalance1          | `balances`          | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Balances.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Balances.html#data-dictionary)                     | 
| OBReadDataProduct2      | `product`           | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Products.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Products.html#data-dictionary)                     |
| OBBeneficiary5          | `beneficiaries`     | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Beneficiaries.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Beneficiaries.html#data-dictionary)           |
| OBReadDataDirectDebit2  | `directDebits`      | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/direct-debits.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/direct-debits.html#data-dictionary)           |
| OBStandingOrder5        | `standingOrders`    | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/standing-orders.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/standing-orders.html#data-dictionary)       |
| OBTransaction6          | `transactions`      | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Transactions.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Transactions.html#data-dictionary)             |
| OBStatement2            | `statements`        | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Statements.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Statements.html#data-dictionary)                 |
| OBScheduledPayment3     | `scheduledPayments` | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/scheduled-payments.html#uml-diagram) [dictionary](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/scheduled-payments.html#data-dictionary) |
| OBOffer1                | `offers`            | [Diagram](https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Offers.html#uml-diagram) [dictionary]( https://openbankinguk.github.io/read-write-api-site3/v3.1.10/resources-and-data-models/aisp/Offers.html#data-dictionary)                        |

<details>
<summary>Example</summary>

**customerUserName.json**
```json
{
  "userName": "customerUserName",
  "accountDatas": [
    {
      "account": {
        "Currency": "GBP",
        "Nickname": "NICKNAME13",
        "AccountType": "Business",
        "AccountSubType": "CurrentAccount",
        "OpeningDate": "2015-06-22T00:00:00.000Z",
        "Account": [
          {
            "SchemeName": "UK.OBIE.SortCodeAccountNumber",
            "Identification": "01020312345678",
            "Name": "General Financial"
          }
        ]
      },
      "party": {
        "PartyId": "0123456789",
        "Name": "0123456789"
      },
      "product": {
        "ProductType": "BusinessCurrentAccount",
        "ProductName": "BUSINESS EXTRA",
        "BCA": {
          "ProductDetails": {
            "Notes": [
              "Product details notes"
            ]
          },
          "Overdraft": {
            "OverdraftTierBandSet": [
              {
                "TierBandMethod": "Whole",
                "AuthorisedIndicator": false,
                "BufferAmount": "50.00",
                "OverdraftTierBand": [
                  {
                    "TierValueMin": "11000.01",
                    "OverdraftFeesCharges": [
                      {
                        "OverdraftFeeChargeDetail": [
                          {
                            "FeeType": "UnauthorisedBorrowing",
                            "FeeRate": "26.40",
                            "ApplicationFrequency": "ChargingPeriod",
                            "CalculationFrequency": "Daily"
                          }
                        ]
                      }
                    ]
                  }
                ]
              },
              {
                "TierBandMethod": "Whole",
                "AuthorisedIndicator": true,
                "OverdraftTierBand": [
                  {
                    "TierValueMin": "0.01",
                    "TierValueMax": "11000.00",
                    "EAR": "10.65"
                  }
                ]
              }
            ]
          },
          "OtherFeesCharges": [
            {
              "FeeChargeDetail": [
                {
                  "FeeCategory": "Servicing",
                  "FeeType": "ServiceCAccountFeeMonthly",
                  "FeeAmount": "6.50",
                  "ApplicationFrequency": "Monthly"
                }
              ]
            }
          ]
        }
      },
      "transactions": [
        {
          "TransactionId": "Ta36790ac991b5cd8581875523c068d5d",
          "Amount": {
            "Amount": "11.00",
            "Currency": "GBP"
          },
          "CreditDebitIndicator": "Debit",
          "Status": "Booked",
          "BookingDateTime": "2023-01-08T00:00:00+00:00",
          "ValueDateTime": "2023-01-08T00:00:00+00:00",
          "BankTransactionCode": {
            "Code": "IssuedCreditTransfers",
            "SubCode": "Charges"
          },
          "ProprietaryBankTransactionCode": {
            "Code": "PAY",
            "Issuer": "LBG"
          },
          "Balance": {
            "Amount": {
              "Amount": "828.00",
              "Currency": "GBP"
            },
            "CreditDebitIndicator": "Credit",
            "Type": "InterimBooked"
          },
          "TransactionInformation": "DEB"
        }
      ],
      "balances": [
        {
          "Amount": {
            "Amount": "828.00",
            "Currency": "GBP"
          },
          "CreditDebitIndicator": "Credit",
          "Type": "InterimBooked",
          "DateTime": "2023-05-15T11:57:04Z"
        }
      ],
      "beneficiaries": [
        {
          "Reference": "BEN REF",
          "CreditorAccount": {
            "SchemeName": "UK.OBIE.SortCodeAccountNumber",
            "Identification": "010203123456789",
            "Name": "BEN REF"
          }
        }
      ],
      "directDebits": [
        {
          "MandateIdentification": "dir deb identification",
          "DirectDebitStatusCode": "Active",
          "Name": "REASSURE",
          "PreviousPaymentAmount": {
            "Amount": "0.00",
            "Currency": "GBP"
          },
          "Frequency": "UK.OBIE.NotKnown"
        }
      ],
      "standingOrders": [
        {
          "Frequency": "IntrvlMnthDay:01:16",
          "Reference": "STAND reference",
          "FirstPaymentDateTime": "2023-07-16T00:00:00+00:00",
          "FirstPaymentAmount": {
            "Amount": "55.00",
            "Currency": "GBP"
          },
          "NextPaymentDateTime": "2023-08-16T00:00:00+00:00",
          "NextPaymentAmount": {
            "Amount": "55.00",
            "Currency": "GBP"
          },
          "FinalPaymentAmount": {
            "Amount": "55.00",
            "Currency": "GBP"
          },
          "StandingOrderStatusCode": "Active",
          "CreditorAccount": {
            "SchemeName": "UK.OBIE.SortCodeAccountNumber",
            "Identification": "80053210344564",
            "Name": "CredName"
          }
        }
      ],
      "scheduledPayments": [],
      "offers": [],
      "statements": [],
      "parties": [
        {
          "PartyId": "123456789",
          "PartyType": "Delegate",
          "FullLegalName": "General Financial",
          "LegalStructure": "UK.OBIE.Sole"
        }
      ]
    }
  ]
}
```
</details>

- The `userName` must not contains spaces
- The json payload with user data should be no larger than ~20k lines: When the payload that contains the user accounts data is larger than ~20k they should be split on the `accountDatas` array.

# Hands on
## Creating the user/s
The user/s could be created manually using the Identity Cloud Platform UI, to do it you will need an admin user with the proper permissions to create new users.
- Log in the Identity Cloud Platform with an admin user
- Switch realm to `alpha`
- Navigate to Identities / manage
- Create the new user from `+ New User` button
> The `UserName` must match with the username field value set in the user accounts data json file. [:eyes: See the examples above](#user-bank-accounts-json-payload-definition)

The users could be created also using the tool `cs-config-manager` provided by Forgerock to push `service-objects` accounts, these service-objects could be an export from another Identity Cloud platform instance.
- Use the command `fr-config-push service-objects` to push the configuration against Identity Cloud Platform to create the service object identities.
> :warning: Currently, the `cs-config-manager` tool is not public, so that only users with access the repository could use the `cs-config-manager` tool.

> We suggest create the users manually.

## Push user accounts data
Previously to push user accounts data, the user must have been created in the Identity Cloud Platform.

> :warning: The API published to perform the creation of user account data is not public and only can be reached from a container deployed in the same cluster and namespace of `test-facility-bank` service.

### Prerequisites
- Have access a container deployed on the same cluster and namespace of `test-facility-bank`.
- Prepare your user json payloads, we recommend create json files as `${userName}.json`
- It must exist the user json files with the accounts data as `<userName>.json` following the json schema published above. [:eyes: See User bank accounts payload definition](#user-bank-accounts-json-payload-definition). 

#### Admin API

| Request | endpoint                                                           | description                                             | Curl command                                                                                                                                                |
|---------|--------------------------------------------------------------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GET     | `http://test-facility-bank:8080/admin/data/user?userId=${user-id}` | API to export user account data by user ID              | curl -i --location --request GET "http://test-facility-bank:8080/admin/data/user?userId=${user-id}"                                                         |
| POST    | `http://test-facility-bank:8080/admin/data/user`                   | API to import user account data, using the json payload | curl -i --location --request POST "http://test-facility-bank:8080/admin/data/user" --header 'Content-Type: application/json' --data-binary "@userName.json" |
| PUT     | `http://test-facility-bank:8080/admin/data/user`                   | API to update user account data, using the json payload | curl -i --location --request PUT "http://test-facility-bank:8080/admin/data/user" --header 'Content-Type: application/json' --data-binary "@userName.json"  |
| DELETE  | `http://test-facility-bank:8080/admin/data/user?userId=${user-id}` | API to delete user account data by user ID              | curl -i --location --request DELETE "http://test-facility-bank:8080/admin/data/user?userId=${user-id}"                                                      |

**Errors**
- The API will return 404 when the user have not created in the Identity Cloud platform previously and rejects the data creation for the user specified in the file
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

## Extras
To help with the process to push the user accounts data you can use the below shell script:
- Copy it into the container with the folder that contains the user accounts data json files as `pushUserData.sh` and make it executable `chmod +x pushUserData.sh`
- This script:
    - Expects a folder named `ingest` with the user accounts data json files
    - Creates a folder named `ingested` with the output of each request for each user
    - Push all files related with the user or users list provided as parameter
    - Catch the error response
    - Write the response per `POST` request in a file on the `ingested` folder

**pushUserData shell script sample**
```shell
#!/bin/bash

#########################################################################################################
# This script has been defined to be used internally to create the customer user account data in SAPI-G
# Needs to be ran inside of a container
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
**Usage**
```shell
./pushUserData.sh -h
Usage: ./pushUserData.sh '<user list>'
Example: ./pushUserData.sh 'userName1 userName2'
The 'username' can't have spaces
```
