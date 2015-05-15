მაგალითი ფარავს შემდეგ ასპექტებს:

* [Demo - საბოლოო პროდუქტი](##Demo)
* [API - დოკუმენტაცია]
* [Maven - პროექტის სტრუქტურა]
* [Test - ტესტირება]
* [Service - თვით მიკროსერვისი]
* [DO - მონაცემთა ობიექტები]
* [Entity / Repository - ბაზასთან მუშაობა]
* [CI & Deployment]

## Demo

1. ბრაუზერით შედით გვერდზე: http://freeuni-sdp-todo.herokuapp.com/
2. მოსინჯეთ აპლიკაცია. შეგიძლიათ ტაკსების დამატება, რამოდენიმეს მონიშვნა წაშლა თუ შეცვლა.
3. თუ იყენებთ Chrome-ს Developer tool-ის ჩასართავად დააჭირეთ F12. სხვა ბრაუზერებსაც აქვთ შესაბამისი საშუალებები იხ [Finding the Development Tools](http://devtoolsecrets.com/secret/general-finding-the-development-tools.html). აქ chrome-ის მაგალითი მოგვყავს:
4. აირჩიეთ Network ტაბი გაგზავნილი და მიღებული პაკეტების სანახავად. დაამატეთ ტასკი ან ჩაატარეთ რაიმე სვა მოქმედება. დაინახავთ მინიმუმ ორ ჩანაწერს, ერთი არის ჩვენი ბრაუზერის მიერ გაგზავნილი რექვესტი, მეორე მიღებული რესპონსი.
![Demo request and response](demo-request-response.png)

5. აირჩიეთ ერთ-ერთი პაკეტი, მაგალითად reponse-ი. მარჯვნივ გამოჩენილი ტაბების საშუალებიტ შეგიძლიათ პაკეტის დეტალები ნახოთ. მაგალითად პაკეტის Content-ი ან მისი Header-ი.

![Demo response content](demo-resonse-content.png)

6. თქვენ თვითონაც შეგიძლიათ მარტივი რექვესტის დაგენერირება. ამისათვის გადაერთეთ cloud storage-ზე.
![Demo switch to cloud](demo-switch-to-cloud.png)
დაამატეთ რაიმე ახალი ტასკი. ამოაკოპირეთ ამ ტასკის id.
![Demo copy task id](demo-copy-id.png)

7. გახსენით ახალი ბრაუზერის ტაბი და შეიყვანეთ რექვესტის URL-ი

<pre>
http://freeuni-sdp-todo.herokuapp.com/webapi/todos/{YOUR COPIED ID HERE}
</pre>

შედეგად მიიღებთ response-ს JSON ფორმატში.

![Demo custom request](demo-custom-request.png)

## CI & Deployment

