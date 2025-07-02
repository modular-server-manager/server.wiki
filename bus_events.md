# Table of contents
- [Server initiative events](#server-initiative-events)
  - [SERVER.STARTING](#serverstarting)
  - [SERVER.STARTED](#serverstarted)
  - [SERVER.STOPPING](#serverstopping)
  - [SERVER.STOPPED](#serverstopped)
  - [SERVER.CRASHED](#servercrashed)
  - [SERVER.DELETED](#serverdeleted)
  - [SERVER.RENAMED](#serverrenamed)
  - [CONSOLE.MESSAGE_RECEIVED](#consolemessagereceived)
  - [CONSOLE.LOG_RECEIVED](#consolelogreceived)
  - [PLAYERS.JOINED](#playersjoined)
  - [PLAYERS.LEFT](#playersleft)
  - [PLAYERS.KICKED](#playerskicked)
  - [PLAYERS.BANNED](#playersbanned)
  - [PLAYERS.PARDONED](#playerspardoned)
- [Core initiative events](#core-initiative-events)
  - [SERVER.CREATED](#servercreated)
- [User initiative events](#user-initiative-events)
  - [SERVER.START](#serverstart)
  - [SERVER.STOP](#serverstop)
  - [SERVER.RESTART](#serverrestart)
  - [SERVER.CREATE](#servercreate)
  - [SERVER.DELETE](#serverdelete)
  - [SERVER.RENAME](#serverrename)
  - [SERVER.LIST](#serverlist)
  - [SERVER.PING](#serverping)
  - [SERVER.SEED](#serverseed)
  - [SERVER.INFO](#serverinfo)
  - [CONSOLE.SEND_MESSAGE](#consolesendmessage)
  - [CONSOLE.SEND_COMMAND](#consolesendcommand)
  - [PLAYERS.KICK](#playerskick)
  - [PLAYERS.BAN](#playersban)
  - [PLAYERS.PARDON](#playerspardon)
  - [PLAYERS.LIST](#playerslist)
  - [GET_VERSIONS.MINECRAFT](#getversionsminecraft)
  - [GET_VERSIONS.FORGE](#getversionsforge)
  - [GET_DIRECTORIES.MINECRAFT](#getdirectoriesminecraft)

# Server initiative events

## SERVER.STARTING
- **Description**: Triggered when a server is starting.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0001`
- **Destination**: user interface

## SERVER.STARTED
- **Description**: Triggered when a server has started.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0002`
- **Destination**: user interface

## SERVER.STOPPING
- **Description**: Triggered when a server is stopping.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0003`
- **Destination**: user interface

## SERVER.STOPPED
- **Description**: Triggered when a server has stopped.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0004`
- **Destination**: user interface

## SERVER.CRASHED
- **Description**: Triggered when a server has crashed.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0005`
- **Destination**: user interface

## SERVER.DELETED
- **Description**: Triggered when a server has been deleted.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x000D`
- **Destination**: user interface

## SERVER.RENAMED
- **Description**: Triggered when a server has been renamed.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `new_name`: `str`
- **Id**: `0x000E`
- **Destination**: user interface

## CONSOLE.MESSAGE_RECEIVED
- **Description**: Triggered when a message was sent in the server chat.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `from`: `str`
    - `message`: `str`
- **Id**: `0x0101`
- **Destination**: user interface

## CONSOLE.LOG_RECEIVED
- **Description**: Triggered when a log message was received from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `content`: `str`
- **Id**: `0x0102`
- **Destination**: user interface

## PLAYERS.JOINED
- **Description**: Triggered when a player joined the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
- **Id**: `0x0201`
- **Destination**: user interface

## PLAYERS.LEFT
- **Description**: Triggered when a player left the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
- **Id**: `0x0202`
- **Destination**: user interface

## PLAYERS.KICKED
- **Description**: Triggered when a player was kicked from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
- **Id**: `0x0203`
- **Destination**: user interface

## PLAYERS.BANNED
- **Description**: Triggered when a player was banned from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
- **Id**: `0x0204`
- **Destination**: user interface

## PLAYERS.PARDONED
- **Description**: Triggered when a player was pardoned from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
- **Id**: `0x0205`
- **Destination**: user interface

# Core initiative events
## SERVER.CREATED
- **Description**: Triggered when a server has been created.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `server_type`: `str`
    - `server_path`: `str`
    - `autostart`: `bool`
    - `mc_version`: `Version`
    - `modloader_version`: `Version`
    - `ram`: `int`
- **Id**: `0x000C`
- **Destination**: user interface

# User initiative events

## SERVER.START
- **Description**: Triggered when a user starts a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0006`
- **Destination**: server

## SERVER.STOP
- **Description**: Triggered when a user stops a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0007`
- **Destination**: server
- **Returns**: `bool`

## SERVER.RESTART
- **Description**: Triggered when a user restarts a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0008`
- **Destination**: server

## SERVER.CREATE
- **Description**: Triggered when a user creates a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `server_type`: `str`
    - `server_path`: `str`
    - `autostart`: `bool`
    - `mc_version`: `Version`
    - `modloader_version`: `Version`
    - `ram`: `int`
- **Id**: `0x0009`
- **Destination**: core
- **Returns**: `bool`

## SERVER.DELETE
- **Description**: Triggered when a user deletes a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x000A`
- **Destination**: core

## SERVER.RENAME
- **Description**: Triggered when a user renames a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `new_name`: `str`
- **Id**: `0x000B`
- **Destination**: core

## SERVER.LIST
- **Description**: Triggered when a user lists the servers.
- **Arguments**: 
    - `timestamp`: `datetime`
- **Id**: `0x000F`
- **Destination**: core
- **Returns**: `List[Dict[str, Any]]`

## SERVER.PING
- **Description**: Triggered when a user pings a server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0010`
- **Destination**: core
- **Returns**: `str`

## SERVER.SEED
- **Description**: Triggered when a user requests the server seed.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0011`
- **Destination**: core
- **Returns**: `str`

## SERVER.INFO
- **Description**: Triggered when a user requests server info.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0012`
- **Destination**: core
- **Returns**: `Dict[str, Any]`

## CONSOLE.SEND_MESSAGE
- **Description**: Triggered when a user sends a message to the server console.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `_from`: `str`
    - `message`: `str`
- **Id**: `0x0103`
- **Destination**: server

## CONSOLE.SEND_COMMAND
- **Description**: Triggered when a user sends a command to the server console.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `command`: `str`
- **Id**: `0x0104`
- **Destination**: server

## PLAYERS.KICK
- **Description**: Triggered when a user kicks a player from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
    - `reason`: `str`
- **Id**: `0x0206`
- **Destination**: server

## PLAYERS.BAN
- **Description**: Triggered when a user bans a player from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
    - `reason`: `str`
- **Id**: `0x0207`
- **Destination**: server

## PLAYERS.PARDON
- **Description**: Triggered when a user pardons a player from the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
    - `player_name`: `str`
- **Id**: `0x0208`
- **Destination**: server

## PLAYERS.LIST
- **Description**: Triggered when a user lists the players of the server.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `server_name`: `str`
- **Id**: `0x0209`
- **Destination**: server
- **Returns**: `list[str]`

## GET_VERSIONS.MINECRAFT
- **Description**: Triggered to get available Minecraft versions.
- **Arguments**: 
    - `timestamp`: `datetime`
- **Id**: `0x0301`
- **Destination**: core
- **Returns**: `list[Version]`

## GET_VERSIONS.FORGE
- **Description**: Triggered to get available Forge versions for a Minecraft version.
- **Arguments**: 
    - `timestamp`: `datetime`
    - `mc_version`: `Version`
- **Id**: `0x0302`
- **Destination**: core
- **Returns**: `Dict[Version, Dict[str, Any]]`

# Get directories events

## GET_DIRECTORIES.MINECRAFT
- **Description**: Triggered to get available Minecraft directories.
- **Arguments**: 
    - `timestamp`: `datetime`
- **Id**: `0x0401`
- **Destination**: core
- **Returns**: `list[str]`
