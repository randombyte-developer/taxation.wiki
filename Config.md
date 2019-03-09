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

Set your currency ID, your central "government" tax account, session duration and the tax rates here. You can also specify commands that are triggered once a session has ended.