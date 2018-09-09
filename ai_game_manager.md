# Description
Provides a lib to be imported from other node to make them detected by the system and to react to special events (arm for example). Contains also a node that maintain information about the state of the nodes connected through the lib.

#### Authors and versions
- **v0.0.0 (A17) @MadeInPierre @furmi**
    - Package created
    - Node and python lib added
- **v0.0.1 (A17/P18) @Mindstan**
    - Cpp lib added

# Configuration

# Communication
## The library
### Clients and subscribtions
Topic Name | Type | Function
--- | --- | ---
`/ai/game_manager/node_ready` | Service | Used by the node to tell this package's node when it finished its initialization and if it succeeded.
`/ai/game_manager/arm` | Topic | (Optional) Trigger the arm event if needed in the node
`/ai/game_manager/status` | Topic | (Optional) Allow the node to be notified when the status of the game is changing (game starts/stops, etc).

## The node