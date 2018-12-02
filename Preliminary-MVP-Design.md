## Functionality/Design Specs

### Profile
#### Public
 - First name
 - Country
#### Private
 - (All inheriting from Public list)
 - Last name
 - Username
 - Email
 - IsActive
#### Properties
 - Creation
 - Modification
 - Access
 - Deletion

### Map
- Country borders, selectable (1 or multiple)
- Initiate search
  - Find someone matching criteria who is actively viewing the app, prompt to ask if the found person wants to enter the chat
    - If yes enter the chat
    - If no (or wait expired), cycle back to search
  - If no matches, say that no one is available in this region to speak at this time

### Chat
 - Texting support (messaging)
 - Websocket
 - View others' profile