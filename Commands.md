# Commands
This script provides you with a set of commands to share your FACEIT information with your viewers.

- [Commands](#commands)
  * [Elo Check Command](#elo-check-command)
    + [Parameters](#parameters)
    + [Text Arguments](#text-arguments)

## Elo Check Command

This command prompts a message with the FACEIT Elo and FACEIT Level of the requested user (by default the streamer) in CSGO. Here's a table with the settings related to this script and how you can modify them.

 ### Parameters
 **Script Settings Tab: ELO CHECK COMMAND**
| Label           | Type   | Description                                                                                                       | Default                                                                    | Mandatory |
| --------------- | ------ | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | --------- |
| Command         | text   | The text that should trigger the Faceit Elo Check                                                                 | !elo                                                                       | **YES**   |
| User Permission | select | The group of users that can use this command                                                                      | everyone                                                                   | **YES**   |
| Specific User   | text   | *This field should only be filled when using the user_specific permission*. The user that **can** use this script | *none*                                                                     | **NO**    |
| User Cooldown   | slider | How long the command should go on cooldown for (in seconds)                                                       | 30                                                                         | **YES**   |
| Message         | text   | The message that will be sent to chat when using the command.                                                     | $username, the Faceit ELO for $player is $elo that makes him level $level. | **YES**   |
| Error Message   | text   | The message that will be sent to chat when using the command and there's an error.                                |                                                                            | **YES**   |

### Text Arguments

You see there are some $args in the default texts, you can use them in your own custom messages they are parsed as follows.

| Argument  | Description                              |
| --------- | ---------------------------------------- |
| $username | The user that invoked this command       |
| $elo      | The value for ELO the script has found   |
| $level    | The value for Level the script has found |
| $player   | The user whose elo is being checked      |

