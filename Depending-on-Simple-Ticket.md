# Custom Events
There are currently 6 custom events that are availible from the Simple Ticket plugin. All events can be cancelled.
* clearPunishmentHistEvent
  - Called when a player's punishment history is cleared
* PunishEvent
  - Called when a player is punished
* RemovePunishmentEvent
  - Called when a punishment is removed (such as tunpunish command)
* ticketClaimEvent
  - Called when a ticket is claimed
* ticketCloseEvent
  - Called when a ticket is closed
* ticketCreateEvent
  - Called when a ticket is created

# Utilities
Simple Ticket has a few built-in utilities used within the project that may also be helpful. 
### timeConverters
* getDuration
  - Converts the given String duration into a second-based duration 
  - Accepts (m, h, hr, d, day) 
  - Ex: Input (1h) -> 3600
* getStringDuration
  - Converts the int into a String time 
  - The int should represent the number of seconds which is desired to be converted