# Purpose
This project is about creating a website for the mighty Pong contest!

# Implements
 1. nice user interface
 2. chat
 3. real-time multiplayer online games

# Conditions
 1. NestJS
 2. Typescript framework
 3. latest stable version library
 4. PostgreSQL, no other database
 5. SPA (possible browser back, forward button)
 6. Chrome, other browser support
 7. must handle error
 8. `docker-compose up --build`, make all done.

## Security concerns
 1. password hashed
 2. SQL injections
 3. server-side validation

## User Account
 1. OAuth of 42 intranet
 2. Unique user name (처음 회원가입시 이미지와 닉네임 수정 가능)
 3. two-factor authentication (QR, email, google authenticator, ARS, 지민인식, 홍채인식, face checking)
 4. friends, see their status
 5. Stat in profile
 6. History, ladder -> public
 
## Chat
 1. public(공개방), private(초대로만 접속), protected(접속시 비번) by password channel
 2. DM \
   a. 여러가지 케이스 고려해야함. (TODO)
 3. block
 4. channel \
   a. creator is automatically channel owner. \
   b. owner can C_UD password \
   c. administrator can kick, ban, mute(for a limited time) / (except for owner)
 5. invite through chat 
   a. e.g. `/invite seongyle`
 6. access other players profiles through the chat interface

## Game

`You have to offer the best user experience possible`

 1. users should be able to play a live Pong game versus another player
directly on the website
 2. matchmaking system
  a. the user can join a queue until they get automatically matched with someone else
 3. customization options (e.g. app skin, skill)
 4. The game must be responsive!



 