## SDK Integration

The steps below assume you already have access to your Prizeout dashboard. If you’ve yet to receive dashboard access, [please contact partner sales contact your partner support team directly.](https://prizeout.com/partners/)

There are various ways to integrate our widget into your application, your implementation team should help you choose the best method of integration based on your desired experience.  Various aspects of the available integration options will be discussed here to help you make the best decision possible. Please consider the pros and cons of each implementation before making a choice, and if you have any questions please feel free to open a ticket and ask or reach out to techsupport@prizeout.com directly for more info.

## Environments 

Prizeout will provide you with two sets of credentials, your initial testing credentials will be for the `sandbox` environment and once all your integration and testing work is completed you will be provided `production` credentials. Environments for all Prizeout native resources can be set with the `Environment` enum; 

```kotlin

Environment.SANDBOX
Environment.PRODUCTION

```