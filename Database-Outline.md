# Welcome to the MapChat wiki!

## Database outline:

### User:
- ID
- Username
- First
- Last
- Email
- IsActive
- *SiteId* (fk)

### Site:
- ID
- Country

### Conversation:
- ID

### GroupChat:
- ID
- *ConversationId* (fk)
- *UserId* (fk)

### Message:
- ID
- *ConversationId* (fk)
- *UserId* (fk)
- Timestamp
- Text