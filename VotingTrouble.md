The [bounty program web site](https://rewards.rchain.coop/) has poor error handling.

It gives the same "technical difficulties" diagnostic in all of the [constraints checked with triggers](https://github.com/dckc/rchain-dbr/blob/master/dbr_triggers.sql):

 - `Your reward votes on this issue would exceed 100%.`
 - `No votes on issues created after the current pay period`
 - other internal errors.

When you get the "oops" message, **check to see if your vote actually worked**. If so, the problem is harmless.

Otherwise, report the problem in [the #bounties channel in discord][b]. Note that the error message itself isn't all that helpful. We need to know exactly what vote you were trying to cast.

Everybody is more than welcome to pitch in and fix these [usability paper cuts in bounty issue #491](https://github.com/rchain/bounties/issues/491).

[b]: https://discordapp.com/channels/375365542359465989/418562733727023114