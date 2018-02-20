postgresql db structure

**tables**
* descs - page descriptions
* events - promo/events descriptions
* accounts - admin account data(hashed, secret info)

for client's side, the app is rendered by ejs + jquery. React is not considered for this part, since the total download size is too big for lightweight communications.

for admin's side, the app is rendered by React. Using material-ui and prebuilt libraries really streamlined the whole process but it is too much dependent on available react libraries. finding an appropriate library was the biggest challenge for me. and if I were to add any other libraries for special purposes, most of them are unnecessarily heavy, outdated or too much complicated.

**get and post**
* client: jquery ajax
* admin: get-superagent(lightweight library to replace jquery ajax), post-fetch(react native)
* data type: json, for image, it is sent via fetch as a formdata