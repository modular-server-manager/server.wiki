# Table of contents
- [Server initiative events](#server-initiative-events)
  - [SERVER.STARTING](#serverstarting)
  - [SERVER.STARTED](#serverstarted)
  - [SERVER.STOPPING](#serverstopping)
  - [SERVER.STOPPED](#serverstopped)
  - [SERVER.CRASHED](#servercrashed)
  - [CONSOLE.MESSAGE_RECEIVED](#consolemessagereceived)
  - [CONSOLE.LOG_RECEIVED](#consolelogreceived)
  - [PLAYERS.JOINED](#playersjoined)
  - [PLAYERS.LEFT](#playersleft)
  - [PLAYERS.KICKED](#playerskicked)
  - [PLAYERS.BANNED](#playersbanned)
  - [PLAYERS.PARDONED](#playerspardoned)
- [User initiative events](#user-initiative-events)
  - [SERVER.START](#serverstart)
  - [SERVER.STOP](#serverstop)
  - [SERVER.RESTART](#serverrestart)
  - [SERVER.CREATE](#servercreate)
  - [SERVER.DELETE](#serverdelete)
  - [SERVER.RENAME](#serverrename)
  - [CONSOLE.SEND_MESSAGE](#consolesendmessage)
  - [CONSOLE.SEND_COMMAND](#consolesendcommand)
  - [PLAYERS.KICK](#playerskick)
  - [PLAYERS.BAN](#playersban)
  - [PLAYERS.PARDON](#playerspardon)
  - [PLAYERS.LIST](#playerslist)


# Server initiative events

## SERVER.STARTING
- **Description**: Triggered when a server is starting.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is starting.
- **Id**: `0x0001`
- **Destination**: user interface

## SERVER.STARTED
- **Description**: Triggered when a server has started.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that has started.
- **Id**: `0x0002`
- **Destination**: user interface

## SERVER.STOPPING
- **Description**: Triggered when a server is stopping.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is stopping.
- **Id**: `0x0003`
- **Destination**: user interface

## SERVER.STOPPED
- **Description**: Triggered when a server has stopped.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that has stopped.
- **Id**: `0x0004`
- **Destination**: user interface

## SERVER.CRASHED
- **Description**: Triggered when a server has crashed.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that has crashed.
- **Id**: `0x0005`
- **Destination**: user interface


## CONSOLE.MESSAGE_RECEIVED
- **Description**: Triggered when a message was sent in the server chat.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `from`: `str`:  The sender of the message.
    - `message`: `str`:  The message that was sent.
- **Id**: `0x0101`
- **Destination**: user interface

## CONSOLE.LOG_RECEIVED
- **Description**: Triggered when a log message was received from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the log message.
    - `log`: `str`:  The log message that was received.
- **Id**: `0x0102`
- **Destination**: user interface


## PLAYERS.JOINED
- **Description**: Triggered when a player joined the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that joined.
- **Id**: `0x0201`
- **Destination**: user interface

## PLAYERS.LEFT
- **Description**: Triggered when a player left the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that left.
- **Id**: `0x0202`
- **Destination**: user interface

## PLAYERS.KICKED
- **Description**: Triggered when a player was kicked from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that was kicked.
- **Id**: `0x0203`
- **Destination**: user interface

## PLAYERS.BANNED
- **Description**: Triggered when a player was banned from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that was banned.
- **Id**: `0x0204`
- **Destination**: user interface

## PLAYERS.PARDONED
- **Description**: Triggered when a player was pardoned from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that was pardoned.
- **Id**: `0x0205`
- **Destination**: user interface


# User initiative events

## SERVER.START
- **Description**: Triggered when a user start a server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is starting.
- **Id**: `0x0006`
- **Destination**: server

## SERVER.STOP
- **Description**: Triggered when a user stop a server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is stopping.
- **Id**: `0x0007`
- **Destination**: server

## SERVER.RESTART
- **Description**: Triggered when a user restart a server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is restarting.
- **Id**: `0x0008`
- **Destination**: server

## SERVER.CREATE
- **Description**: Triggered when a user create a server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is creating.
- **Id**: `0x0009`
- **Destination**: core

## SERVER.DELETE
- **Description**: Triggered when a user delete a server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is deleting.
- **Id**: `0x000A`
- **Destination**: core

## SERVER.RENAME
- **Description**: Triggered when a user rename a server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that is renaming.
    - `new_name`: `str`:  The new name of the server.
- **Id**: `0x000B`
- **Destination**: core


## CONSOLE.SEND_MESSAGE
- **Description**: Triggered when a user send a message to the server console.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `from`: `str`:  The sender of the message.
    - `to`: `str`:  The recipient of the message.
    - `message`: `str`:  The message that was sent.
- **Id**: `0x0103`
- **Destination**: server

## CONSOLE.SEND_COMMAND
- **Description**: Triggered when a user send a command to the server console.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the command.
    - `command`: `str`:  The command that was sent.
- **Id**: `0x0104`
- **Destination**: server


## PLAYERS.KICK
- **Description**: Triggered when a user kick a player from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that was kicked.
    - `reason`: `str`:  The reason of the kick.
- **Id**: `0x0206`
- **Destination**: server

## PLAYERS.BAN
- **Description**: Triggered when a user ban a player from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that was banned.
    - `reason`: `str`:  The reason of the ban.
- **Id**: `0x0207`
- **Destination**: server

## PLAYERS.PARDON
- **Description**: Triggered when a user pardon a player from the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
    - `player_name`: `str`:  The name of the player that was pardoned.
- **Id**: `0x0208`
- **Destination**: server

## PLAYERS.LIST
- **Description**: Triggered when a user list the players of the server.
- **Arguments**: 
    - `timestamp`: `int` : The timestamp of the event.
    - `server_name`: `str`:  The server that received the message.
- **Returns**: 
    - `list`:  The list of players of the server.
- **Id**: `0x0209`
- **Destination**: server
