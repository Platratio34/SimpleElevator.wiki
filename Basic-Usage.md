In the plugin elevators are stored as a series of y levels, so you can have multiple physical locations using the same elevator as long as the elevations and floor names are the same.

- To make a new elevator run `/elev add <name>` with the name of the elevator you want to create.
- Then enter an edit session with `/elev edit <name>`.
- Within an edit session, you can edit the floors of an elevator without having to constantly reference the elevator name.
- To add a new floor to the elevator, while in an edit session run `/elev <floor> add`, `<floor>` should be a number.
- The parameters that can be changed about a floor are y level, name, and icon.
  - To edit a parameter run `/elev <floor> <y|name|icon> <value>`.
- To exit an edit session use `/elev exit`.
- To make a sign act as a user interface for the elevator use `/elev make <elevator>` while looking at a sign.
- For in game help run `/elev help`.