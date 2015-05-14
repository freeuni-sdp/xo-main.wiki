##მიკროსერვისი

თითოეული მიკროსერვისი წარმოადგენს დამოუკიდებელ ერთეულს, რომელიც 
ერთ კონკრეტულ ამოცანათა ჯგუფს ემსახურება. მიკროსერვისზე მიმართვა ხდება
URI-ს საშუალებით. მიკროსერვისის გამომყენებელს შეუძლია ამ URI-ს სტანდარტული
HTTP მეთოდებით (GET,POST,PUT,DELETE) მიმართვა, ანუ მიკროსერვისს კლიენტი
უგზავნის HTTP Request-ს და მიკროსერვისი პასუხობს მას HTTP Response-ით. 
წარმატების შემთხვევაში Response-ი (უმეტეს შემთხვევაში) შეიცავს მოთხოვნილ
მონაცემებს JSON ფორმატში. ამ შემთხვევაში სტსტუს კოდია 200. წარუმატებლობის
შემთხვევაში Response-ი შეიცავს შეცდომის შესაბამის სტატუს კოდს. 

http://www.restapitutorial.com/

##API
ყველა იმ რექვესტების ერთობლიობას, რომლებზეც მიკროსერვისი პასუხობს, შესაბამის 
რესპონსებს და ორივე მხარის გადასაცემი JSON მონაცემების სტრუქტურის სპეციფიკაციას
მიკროსევისის API-ს ეძახიან. მიკროსევისის API არის იგივე რაც კლასისათვის ინტერფეისი.
მიკროსერვისის API არის ერთგვარი კონტრაქტი მიკროსერვისის ავტორსა და მის გამომყენებლებს შორის.

ყველაზე მარტივ შემთხვევაში API-ს დოკუმენტაცია არის მისი ტექსტური აღწერა.
არსებობს აგრეთვე API-ს აღწერის ენები და შესაბამისი ინსტრუმენტები.

https://apiary.io/how-it-works

##Microservice Architecture

[[Microservice, APIs exposed, APIs used|microservice-one.png]]
[[Microservices using each other APIs build an application|microservice-many.png]]
[[Inside life of a microservice|microservice-inside.png]]
[[Use this scratchpad to draw ho microservices talk to each other in particular use case|microservice-scratchpad.png]]


