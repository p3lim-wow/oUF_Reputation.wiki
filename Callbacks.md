### element:PreUpdate(_unit_)

Called before the element has been updated.

- `self` - the Reputation element
- `unit` - the unit for which the update has been triggered _(string)_


### element:PostUpdate(_unit, cur, max, factionName, factionID, standingID, standingText, pendingReward_)

Called after the element has been updated.

- `self`          - the Reputation element
- `unit`          - the unit for which the update has been triggered _(string)_
- `cur`           - the current reputation with the tracked faction _(number)_
- `max`           - the maximum reputation with the tracked faction _(number)_
- `factionName`   - the name of the tracked faction _(string)_
- `factionID`     - the identifier for the tracked faction _(number)_
- `standingID`    - the identifier for the standing for the tracked faction _(number)_
- `standingText`  - the name of the standing for the tracked faction _(string)_
- `pendingReward` - indicates if there's a pending paragon reward with the faction _(boolean)_
