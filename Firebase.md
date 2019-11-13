## Why?

We chose Firebase as a backend for many reasons.

* Pros: 
  1. More secure
  2. Massively scalable, if you have higher demand just pay Google more, no need to worry about infrastructure
  3. Most of the team can focus on the front end
  4. Built by a highly reputable company: Google
  5. Built-in real time database events, no need to create your own WebSocket server and scale it
  6. Cloud Functions for extended functionality
  7. Faster time to market / get stuff done faster
* Cons:
  1. Additional time to learn Firebase and how to use it properly
  2. Firebase is limited in functionality, your front end will be heavily influenced by Firebase's capabilities
  3. Downtime isn't your fault (usually) and theres nothing you can do
  4. More expensive if your product becomes huge compared to a custom built solution

With limited time to create this complex product it just made sense to not worry about a backend and just take a little bit of time to learn Firebase.

## Cloud Firestore

Cloud Firestore is the built in database for Firebase, it allows for real time events for the front end to hook into via WebSockets. Firestore is essentially a huge JSON object. Firestore has collections which can be thought of as tables from SQL and documents as rows. Additionally sub collections can be added to documents to allow even more flexibility

### Users

After a user registers using the normal Firebase procedures, we prompt for additional info from the user such as their avatar_url (profile pic), calling (role in the church), first and last name, and phone number. This additional info is inserted into the "users" collection with an "id" pointing to the normal Firebase user database.

This way we are linking a user's additional info we want in a separate location from the default Firebase user database

### DirectMessages
### Assignments
### Councils
