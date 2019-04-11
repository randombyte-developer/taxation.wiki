### `/taxation session info [player]` or `/taxes [player]`

*Permission without the `[player]` argument: `taxation.session.info.self`*

*Permission with the `[player]` argument: `taxation.session.info.others`*

Shows info about how the current tax session, like the remaining time, your income and taxes as if they were calculated now. You can edit this message in the [config](https://github.com/randombyte-developer/taxation/wiki/Config).


### `/taxation session reset`
*Permission: `taxation.session.reset`*

Ends the current session and calculates all taxes.

### `/taxation session clear <user>`
*Permission: `taxation.session.clean`* (yes, it's 'clean' and not 'clear')

Removes the taxes for the current session. If the user had an income of 30,000$ before the command was run, those 30,000$ would not be taken into account for the tax calculation. Any further income until the session ends is still accounted for.

## Tax exemption

Players with the permission `taxation.taxes.exempt` won't be taxed.