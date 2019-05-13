# Interacting with Chat Bot
Users can interact with the coffee chat bot by directly sending a message to the chat-bot.

## Directives:
Chat bot understands commands that begin with one of the following directives:
* `SHOW`
* `UPDATE`
* `HELP` 

## Subcommands and Optional Arguments:
While all of the above directives are valid commands, each of these directives can be preceded by a valid subcommand and optional arguments. Subcommands will be interpreted to be the second word in your message to the chat bot. Any values that you pass in after the subcommand will be interpreted as an optional argument.

### Valid Subcommands for `SHOW`
* `SHOW DAYS` : shows what days a user is signed up to be pair on
* `SHOW SKIP` : shows whether a given user is planning to skip their next match or not
* `SHOW WARNINGS` : shows whether a user will receive warning notification before any of their match days
* `SHOW FALLBACK`: shows who the fallback user is

### Valid Subcommands for `UPDATE`
* `UPDATE DAYS [MON TUE WED THU FRI SAT SUN]` : updates the days a user will be matched
* `UPDATE SKIP [0 1]` : updates the skip_next_match of a user. Note: this value will get cleared after matches are sent out for the day that you skipped
* `UPDATE WARNINGS [0 1]` : updates the warning notification setting for a user
* `UPDATE FALLBACK [email]`: updates the fallback user

### Valid Subcommands for `HELP`
* `HELP` : shows the general help docs and links to this wiki
* `HELP SHOW`: shows the commands for the `SHOW` directive
* `HELP UPDATE`: shows the commands for the `UPDATE` directive 

