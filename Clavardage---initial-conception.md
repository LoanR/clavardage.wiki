# Chatting app
> **Feature**: App base  
> **Epic**: [Basic start functionnalities](https://github.com/LoanR/clavardage/issues/1)  
> **Designer**: [LoanR](https://github.com/LoanR)  
> **Developer**: [LoanR](https://github.com/LoanR)

## Goals
* Allow real time chatting
* Create public places where everyone can talk
<img alt="Clavardage mock-up" src="https://user-images.githubusercontent.com/20277922/56282752-2b93fa80-6110-11e9-9c5e-7df81fffc757.png" height="350" />

## Strategic fit
Learn basic Node.js development with an app using websocket.  
Nothing too fancy here, _socket.io_, _express_, _ejs_. Lets focus on back-end and not too much on stylesheet.

## Requirements
| Title | User story | Importance | Notes | Task |
|---|---|---|---|---|
| [Real time chatting task](https://github.com/LoanR/clavardage/issues/2) | A user can give its username, choose a room and talk to everyone connected to this room | Must have | At arrival on any page, the user must give its username to a js prompt. This username follows certain rules (length, not null...). This username is stored in the session. | [User identification](https://github.com/LoanR/clavardage/issues/3) |
| | | Must have | The "identified" user can choose one room in a list. This room shows a link to the home and the name of the room. Everything that happened in this room is displayed: the back-end have to keep updated an object with each room and each event. There will be no database (remember, small simple app). Events must be clearly identified because they aren't diplayed the same way. There are user messages, connection logs and day history. | [Room history](https://github.com/LoanR/clavardage/issues/4) |
| | | Must have | The user can type in an input to broadcast a message to all users connected to this room. The message must be secured with _ent_. The message is then added to the room object and emitted to all users. | [Messages broadcasting and persistance](https://github.com/LoanR/clavardage/issues/5) |
| | | Should have | The back-end also create automatic, lets say, "logs" for user "login", user "logout", and new day. These "logs" are also stored in room object and brodcasted. | [Automatic server messages](https://github.com/LoanR/clavardage/issues/6) |
|[Room creation](https://github.com/LoanR/clavardage/issues/7) | A user can create a new public room to talk about a new subject | Should have | The landing shows all created rooms and inputs to create a new one with a title and a subject. Sent data must follow certain rules. On creation, user is redirected to the new room. | [Room creation](https://github.com/LoanR/clavardage/issues/7) |