**მნიშვნელოვანია!** ამ გვერდის გაცნობამდე წაიკითხეთ [[Technology]]

## xo მიკროსერვისები

[[Technology]]

| Microservice |   Public API     | Internal API        | Uses API            |
| ------------ | ---------------- | ------------------- | ------------------- |
| **signin**       | xo-signin        |                     | xo-users, email     |
| **login**        | xo-login         | xo-auth, xo-users   | tbl-users           |
| **rooms**        | xo-rooms         |                     | xo-auth, tbl-rooms  |
| **game**         | xo-game          | xo-auth             | xo-auth, xo-achiev, xo-history|
| **chat**         | xo-chat          | xo-auth, xo-users   | xo-auth, tbl-chat   |
| **achiev**       | xo-achiev-r      | xo-achiev-w         | tbl-achiev          |
| **history**      | xo-hisrory-r     | xo-history-w        | tbl-history         |


##აპლიკაციები

| App          |   UI             | Uses API            |
| ------------ | ---------------- | ------------------- |
| **webui**       | Browser          | xo-signin, xo-login, xo-rooms, xo-game, xo-chat, xo-archiev-r, xo-history-r  |
| **bot**          | Console          | xo-login, xo-rooms, xo-game (xo-chat, xo-archiev-r, xo-history-r)  |

