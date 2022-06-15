## Bank simulation
> The [securebanking-openbanking-uk-rs](https://github.com/SecureBankingAccessToolkit/securebanking-openbanking-uk-rs) repository contains the RS source, including the Bank Simulator.

You need to build a Docker image for the RS per the README in this repository.

In a Production system, you would not deploy this component but instead would implement a [Bank client](#Bank-client) to communicate securely with your backend systems for actioning API requests.


## Bank client