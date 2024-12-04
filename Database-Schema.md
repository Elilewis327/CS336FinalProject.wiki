# Firestore Schema

## Collections and Documents

### **Rooms**
- **Document ID:** Auto-generated
- **Fields:**
  - `name` (string): The name of the room.
  - `users` (reference[]): An array of references to the `users` collection.
  - `timestamp` (timestamp): The time the room was created.
- **Subcollections:**
  - **Chats:**
    - **Document ID:** Auto-generated
    - **Fields:**
      - `message` (string): The chat message content.
      - `sender` (reference): A reference to the sender in the `users` collection.
      - `timestamp` (timestamp): The time the message was sent.

---

### **Users**
- **Document ID:** Username
- **Fields:**
  - `timestamp` (timestamp): The time the user record was created.
  - `username` (string): The username of the user.
  - `rooms` (reference[]): An array of references to the `rooms` collection.