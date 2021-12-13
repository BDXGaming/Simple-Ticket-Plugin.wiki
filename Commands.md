# Commands
## /newticket
### Aliases
- ntick
- nt
### Use
- This command is used to open a new ticket. Creates a new ticket if the user doesn't have an existing ticket and isn't currently punished.
### Permission
- ticket.ticket


## /tickets

### Aliases 
- listtickets
### Use
- Shows a list of all open tickets on the given server
### Permission
- ticket.ticket.staff

## /ticket
### Aliases
- tr
## Use
This is the main ticket command used in the plugin. This command is used to either reply to an existing ticket, check the ticket message history of a ticket, or to close a currently open ticket. 
### Permission(s)
- ticket.ticket (To reply to tickets that the player has open)
- ticket.ticket.staff (To claim,close,history of tickets)

## treload
### Aliases
- ticketreload
### Use
- Reloads the configuration file for the plugin and reconnects to the database that the plugin is using.
### Permission
- ticket.reload

## /tpunish
### Aliases
- tban
- tblock
### Use
- This command prevents users from opening tickets for the time given in the command
- /<command> <user> <duration> <reason>
- See Punishments for more details
### Permission 
- ticket.ticket.staff

## /tunpunish
### Aliases
- tunmute
- tunban
- tfree
### Use
- This command removes an active punishment from a player, means that they can once more open tickets. /<command> <player>
### Permission
- ticket.ticket.staff

## /thist
### Aliases
- thistory
### Use
- This allows the executor to view the punishment history for a given user. /<command> <player>
### Permission
- ticket.ticket.staff

## /viewpunishments
### Aliases
- tactivepunishments
- tlive
### Use
- This shows the names of all players who are currently punished. /<command> 
### Permission
- ticket.ticket.staff

## cleartickethist
### Aliases
- thistclear
- clearhist
### Use
- Clears the Simple-Ticket punishment history for the given user. /<command> <player>
### Permission
- ticket.ticket.staff.clearhist
