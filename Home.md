# Welcome to the MapChat wiki!

## Database outline:

### User:
- ID
- Username
- First
- Last
- Email
- <SiteId>

### Site:
- ID
- Country

### Conversation:
- ID

### GroupChat:
- ID
- <ConversationId>
- <UserId>

### Message:
- ID
- <ConversationId>
- <UserId>
- Timestamp
- Text