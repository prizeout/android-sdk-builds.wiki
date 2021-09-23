## SDK Integration

The steps below assume you already have access to your Prizeout dashboard. If you’ve yet to receive dashboard access, [please contact partner sales contact your partner support team directly.](https://prizeout.com/partners/)

There are various ways to integrate our widget into your application, your implementation team should help you choose the best method of integration based on your desired experience.  Various aspects of the available integration options will be discussed here to help you make the best decision possible. Please consider the pros and cons of each implementation before making a choice, and if you have any questions please feel free to open a ticket and ask or reach out to techsupport@prizeout.com directly for more info.

## Environments 

Prizeout will provide you with two sets of credentials, your initial testing credentials will be for the `sandbox` environment and once all your integration and testing work is completed you will be provided `production` credentials. Environments for all Prizeout native resources can be set with the `Environment` enum; 

``` kotlin

Environment.SANDBOX
Environment.PRODUCTION

```

## Extending `PrizeoutActivity` 

The quickest way to get up and running is to extend `PrizeoutActivity` and pass in your credentials and associated runtime information. Our package includes a fragment that will render everything you need as well. A simple implementation would look as follows: 

``` kotlin
class SecondFragment : PrizeoutActivity(Credentials(
    sessionId="8",
    partnerId="298dad54-4d58-4aba-a374-636ec1c8c991",
    apiKey="9c561f2285c1e4142ab41fa4de67b3f1",
    userId="123",
    email="test@prizeout.com",
    balance=2000
    environment=Environment.SANDBOX
)) {
    override fun onInit() {
        //Handle any startup related operations
    }

    override fun onClose() {
        //Handle the navigation that should occur when the widget is closed 
    }

}
```

#### Using Balance Bins 
If you would prefer to pass across a range for your users balance you can do so with balance bins or by directly passing `blanceMin` and `balanceMax` working off the previous example you would switch it to one of the following:

directly passing `balanceMin` and `balanceMax`:
``` kotlin
class SecondFragment : PrizeoutActivity(Credentials(
    sessionId="8",
    partnerId="298dad54-4d58-4aba-a374-636ec1c8c991",
    apiKey="9c561f2285c1e4142ab41fa4de67b3f1",
    userId="123",
    email="test@prizeout.com",
    balanceMin=0, 
    balanceMax=50000,
    environment=Environment.SANDBOX
)){...}
```

using our pre-configured balance bins
```kotlin
class SecondFragment : PrizeoutActivity(Credentials(
    sessionId="8",
    partnerId="298dad54-4d58-4aba-a374-636ec1c8c991",
    apiKey="9c561f2285c1e4142ab41fa4de67b3f1",
    userId="123",
    email="test@prizeout.com",
    balanceBin=BalanceBin.MIN1000000_MAX2500000,
    environment=Environment.SANDBOX
)){...}
```

For reference the following balance bins have been pre-configured
``` kotlin
BalanceBin.MIN000_MAX10000
BalanceBin.MIN10000_MAX25000
BalanceBin.MIN25000_MAX50000
BalanceBin.MIN50000_MAX100000
BalanceBin.MIN100000_MAX250000
BalanceBin.MIN250000_MAX500000
BalanceBin.MIN500000_MAX1000000
BalanceBin.MIN1000000_MAX2500000
BalanceBin.MIN2500000_MAX5000000
BalanceBin.MIN5000000_MAX_UNLIMITED
```

You can use `BalanceBin.getRangeForBalance(balance: Int)` to easily resolve the balance bin for a given balance. 

