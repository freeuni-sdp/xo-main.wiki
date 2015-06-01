**მნიშვნელოვანია!** ამ გვერდის გაცნობამდე წაიკითხეთ [[Technology]]

## xo მიკროსერვისები და აპლიკაციები

| Microservice  App |   Resonsobility     |
| ------------ | ---------------- |
| **signin**       | |
| **login**        | სერვისს ევალება მომხმარებლის მიერ მითითებული სახელითა და პაროლით თამაშში შესვლა.ასევე მომხმარებლის მიერ პაროლის დავიწყების შემთხვევაში,მისი აღდგენა იმეილის საშუალებით.|
| **rooms**        | |
| **game**         | |
| **chat**         | |
| **achiev**       | სერვისს ევალება თამაშის შემდეგ კონკრეტული მომხმარებლების შედეგები შეინახოს, როცა საჭირო იქნება კონკრეტული მოთამაშის დაგროვილი ჯამური ქულის შესახებ გვითხრას და აგრეთვე სხვა მომხმარებლებთან მიმართებაში დაგროვილი ქულებით, რომელ ადგილს იკავებს, ისიც დააბრუნოს. |
| **history**      | |
| **webui**        | მომხმარებლებს სთავაზობს ვებ ინტერფეისს. მომხმარებლის რეაქციის საფუძველზე აგენერირებს HTTP request-ებს და აგზავნის შესაბამის მიკროსერვისზე. აანალიზებს მირებულ პასუხს და აჩვენებს მომხმარებელს HTML ფორმატში. გამოიყენება HTML5 და jQuery ტექნოლოგიები |
| **bot**          | |

### API-ები
|  API         | Microservice     | ApiAry  URI                       |
| ------------ | ---------------- | --------------------------------- |
|    xo-signin | **signin**       | http://docs.xosignin.apiary.io/#  |
|    ...       | ....             |                                   |


### API-ების ურიერთგამოძახება
| Microservice |   Public API     | Internal API        | Uses API            |
| ------------ | ---------------- | ------------------- | ------------------- |
| **signin**       | xo-signin        |                     | xo-users, email     |
| **login**        | xo-login         | xo-auth, xo-users   | tbl-users           |
| **rooms**        | xo-rooms         |                     | xo-auth, tbl-rooms  |
| **game**         | xo-game          | xo-auth             | xo-auth, xo-achiev, xo-history|
| **chat**         | xo-chat          | xo-auth, xo-users   | xo-auth, tbl-chat   |
| **achiev**       | xo-achiev-r      | xo-achiev-w         | tbl-achiev          |
| **history**      | xo-hisrory-r     | xo-history-w        | tbl-history         |


| App          |   UI             | Uses API            |
| ------------ | ---------------- | ------------------- |
| **webui**       | Browser          | xo-signin, xo-login, xo-rooms, xo-game, xo-chat, xo-archiev-r, xo-history-r  |
| **bot**          | Console          | xo-login, xo-rooms, xo-game (xo-chat, xo-archiev-r, xo-history-r)  |