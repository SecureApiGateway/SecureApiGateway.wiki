### `Payment limitation breach` simulation Solution
As a sandbox platform the implementation is limited and cannot  simulate the real behaviour of an ASPS, so that the secure api gateway platform provides to the customer a way to simulate when a payment would breach a limitation following the below logic:
- The TPP can add the header `x-vrp-limit-breach-response-simulation` with a value from the table [header values definitions](#header-values-definitions).
- **Header value pattern**: `ControlParameters.PeriodicLimits.PeriodType`-`ControlParameters.PeriodicLimits.PeriodAlignment`
- The header `x-vrp-limit-breach-response-simulation` value pattern needs to match with the `PeriodType` and `PeriodAlignment` values set in the consent request `ControlParameters.PeriodicLimits`.

Look in the headers of each VRP payment submission request and determine behaviour based on that header value.
- **PeriodType**: Day, Week, Fortnight, Month, Half-year, Year
- **PeriodAlignment**: Consent, Calendar
> For example, we might have a header `x-vrp-limit-breach-response-simulation` with the value `Day-Consent` that would control what responses a TPP would get from a VRP payment submission following the `Header values definitions` table.

**Example**
```shell
# pattern header value $PeriodType-$PeriodALignment
x-vrp-limit-breach-response-simulation: Month-Calendar
```
**Payload: Control Parameters section**
```json
{
  "Data": {
    "ReadRefundAccount": null,
    "ControlParameters": {
      "ValidFromDateTime": "2022-11-09T10:17:08+02:00",
      "ValidToDateTime": "2022-11-19T10:17:08+02:00",
      "MaximumIndividualAmount": {
        "Amount": "10.01",
        "Currency": "GBP"
      },
      "PeriodicLimits": [
        {
          "PeriodType": "Month",
          "PeriodAlignment": "Calendar",
          "Amount": "10.01",
          "Currency": "GBP"
        }
      ],
      "VRPType": [
        "UK.OBIE.VRPType.Sweeping"
      ],
      "PSUAuthenticationMethods": [
        "UK.OBIE.SCANotRequired"
      ],
      "PSUInteractionTypes": [
        "InSession"
      ]
    },
    "Initiation": {}
  }
}
```
**Response**
```json
{
    "Code": "400",
    "Id": "f1bc316db3a76156f5d9265ee766907a",
    "Message": "[Status: 400 Bad Request]",
    "Errors": {
        "ErrorCode": "UK.OBIE.Rules.FailsControlParameters",
        "Message": "Unable to complete payment due to payment limit breach, periodic limit of '10.01' 'GBP' for period 'Month' 'Calendar' has been breached"
    }
}
```
### Header values definitions

| Header value       | code                                   | https status | Error Message                                                                                                                                                  |
|--------------------|----------------------------------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Day-Consent        | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Week-Consent       | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Fortnight-Consent  | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Month-Consent      | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Half-year-Consent  | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Year-Consent       | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Day-Calendar       | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Week-Calendar      | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Fortnight-Calendar | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Month-Calendar     | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Half-year-Calendar | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |
| Year-Calendar      | `UK.OBIE.Rules.FailsControlParameters` | 400          | Unable to complete payment due to payment limit breach, periodic limit of '$Amount' '$Currency' for period '$PeriodType' '$PeriodAlignment' has been breached. |

### Exception cases
- When the header value don't match with the periodType and periodAlignment:
  ```json
    {
        "Code": "400",
        "Id": "31f61cb569ccf9185ab6596cdced021d",
        "Message": "[Status: 400 Bad Request]",
        "Errors": {
            "ErrorCode": "OBRI.Request.Data.vrp.limit.breach.simulation.invalid.header.value",
            "Message": "Invalid Header value 'Month-WrongValue', unable to simulate the payment limitation breach"
        }
    }
  ```
- When the header `x-vrp-limit-breach-response-simulation` send in the request is empty, the limitation breach simulation will be skipped and the normal VRP payment submission process will be executed.
- Only the header `x-vrp-limit-breach-response-simulation` will be supported for limitation breach simulation.


## Spec References
- [VRP Control parameters 3.1.9](https://openbankinguk.github.io/read-write-api-site3/v3.1.9/resources-and-data-models/vrp/domestic-vrp-consents.html#obdomesticvrpcontrolparameters)

### OBDomesticVRPControlParameters
> Focus on `ControlParameters.PeriodicLimits`

| Name                            | Path                                                 | Definition                                                                                                                                                                                                                                                               | Type                                         |
|---------------------------------|------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| PeriodicLimits (0..*)           | `ControlParameters.PeriodicLimits`                   | Maximum amount that can be specified in all payment instructions in a given period under this VRP consent. If the PeriodAlignment is Calendar, the limit is pro-rated in the first period to the remaining number of days                                                | N/A                                          |
| PeriodType (1..1)               | `ControlParameters.PeriodicLimits.PeriodType`        | Period type for this period limit                                                                                                                                                                                                                                        | Day, Week, Fortnight, Month, Half-year, Year |
| PeriodAlignment (1..1)          | `ControlParameters.PeriodicLimits.PeriodAlignment`   | Specifies whether the period starts on the date of consent creation or lines up with a calendar. As the ISO calendar does not support or provide any guidance on when a fortnight should start, hence for a PeriodType of Fortnight the PeriodAlignment must be Consent. | Consent, Calendar                            |
| Amount (1..1)                   | `ControlParameters.PeriodicLimits.Amount`            | A number of monetary units specified in an active currency where the unit of currency is explicit and compliant with ISO 4217.                                                                                                                                           | N/A                                          |
| Currency (1..1)                 | `ControlParameters.PeriodicLimits.Currency`          | A code allocated to a currency by a Maintenance Agency under an international identification scheme, as described in the latest edition of the international standard ISO 4217 "Codes for the representation of currencies and funds".                                   | ActiveOrHistoricCurrencyCode                 |
### Examples
_created on 06-Jun-2021_
```json
{
  "PeriodType": "Month",
  "PeriodAlignment": "Calendar",
  "Amount": "300.00",
  "Currency": "GBP"
}
```
| Period | Start       | End         | Applicable Limit |
|--------|-------------|-------------|------------------|
| 1      | 06-Jun-2021 | 30-Jun-2021 | 250.00 GBP       |     
| 2      | 01-Jul-2021 | 31-Jul-2021 | 300.00 GBP       |     
| 3      | 01-Aug-2021 | 31-Aug-2021 | 300.00 GBP       |

_created on 05-Jun-2021_
```json
{
  "PeriodType": "Month",
  "PeriodAlignment": "Consent",
  "Amount": "500.00",
  "Currency": "GBP"
}
```
| Period | Start       | End         | Applicable Limit |
|--------|-------------|-------------|------------------|
| 1      | 05-Jun-2021 | 04-Jul-2021 | 500.00 GBP       |
| 2      | 05-Jul-2021 | 04-Jul-2021 | 500.00 GBP       |
| 3      | 05-Aug-2021 | 04-Sep-2021 | 500.00 GBP       |

_created on 05-Jun-2021_
```json
{
  "PeriodType": "Year",
  "PeriodAlignment": "Calendar",
  "Amount": "500.00",
  "Currency": "GBP"
}
```
| Period | Start       | End         | Applicable Limit             |
|--------|-------------|-------------|------------------------------|
| 1      | 06-Jun-2021 | 31-Dec-2021 | 286.30 GBP (500 x 209 / 365) |
| 2      | 01-Jan-2022 | 31-Dec-2022 | 500.00 GBP                   |
| 3      | 01-Jan-2023 | 31-Dec-2023 | 500.00 GBP                   |

_created on 05-Jun-2021_
```json
{
  "PeriodType": "Year",
  "PeriodAlignment": "Consent",
  "Amount": "500.00",
  "Currency": "GBP"
}
```
| Period | Start       | End         | Applicable Limit |
|--------|-------------|-------------|------------------|
| 1      | 05-Jun-2021 | 04-Jun-2022 | 500.00 GBP       |
| 2      | 05-Jun-2022 | 04-Jun-2023 | 500.00 GBP       |
| 3      | 05-Jun-2023 | 04-Jun-2024 | 500.00 GBP       |