There are three config files in the `config/taxation` folder:

- `general.conf`
- `texts.conf`
- `persistence-database.conf` (don't edit this one)

## `general.conf`

```
currency="economylite:coin"
session-duration="24h"
# Commands that should be run when a session has stopped.
session-end-commands=[
    "say The session has ended!"
]
taxation-rates {
    "1000"=1.5
    "10000"=3.5
    "50000"=4.0
    "100000"=5.0
}
virtual-tax-account="taxes"
```

Set your currency ID, your central "government" tax account, session duration and the tax rates here. You can also specify commands that are triggered once a session has ended. Format duration as specified [here](https://github.com/randombyte-developer/kosp/blob/master/InstructionsForPluginUsers.md#durations-).

## `texts.conf`

```
broadcast="&eThe tax session has ended and a total of %tax_total% %currency_symbol% has been collected!"
info=[
    "&2==== Tax info ====",
    "Remaining session time: %remaining_duration%",
    "Income for this session: %session_income% %currency_symbol%",
    "Current tax rate: %tax_percentage%%",
    "Current tax due: %tax_total% %currency_symbol%",
    "Total tax payed in the past: %tax_history_total% %currency_symbol%"
]
taxed="&eYou have been taxed %tax_percentage%% totalling %tax_total% %currency_symbol%. You made a total of %session_income% %currency_symbol% over %session_duration%."
```

Use formatting codes (`&2`) to color your texts.