**მბიშვნელოვანია!** ამ გვერდის გაცნობამდე წაიკითხოთ [[Technology]]

მაგალითი ფარავს შემდეგ ასპექტებს:

* [Demo - საბოლოო პროდუქტი](#demo)
* [API - დოკუმენტაცია](#api)
* [Maven - პროექტის სტრუქტურა](#maven)
* [Test - ტესტირება](#test)
* [Service - თვით მიკროსერვისი](#service)
* [DO - მონაცემთა ობიექტები](#do)
* [Entity / Repository - ბაზასთან მუშაობა](#entity)
* [CI & Deployment](#deploy)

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

##API
ამ სერვისის API დოკუმენტირებულია API Blueprint-ის საშუალებით, ApiAry სერვისის საშუალებით.

1. დაათვალიერეთ დოლუმენტაცია http://docs.todocore.apiary.io/#
მონახეთ მეთოდების სია მოკლე აღწერით. აირჩიეთ პირველი მეთოდი.

![Api example methods](api-example-methods.png)

2. გადაერთეთ Console რეჟიმში Console ან Try ღილაკის საშუალებით.

![Api example try](api-example-try.png)


3. გამოიძახეთ მეთოდი და ნახეთ შედეგი. მიაქციეთ ყურადრება რომ მეთოდის გამოძახება ხდება რეალურ სერვერზე. ანუ რექვესტი იქმნება ავტომატურად სპეციფიკიაციის საფუძველზე.

![Api example call](api-example-call.png)

4. იმ შემთხვევაში თუ რეალური სერვერი ჯერ არ არის მზად ექსპერიმენტების ჩატარება შესაძლებელია სერვერის მოკთან რომელიც სპეციფიკაციის საფუძველზე ავტომატურად დაგენერირდა.

![Api example server mock](api-example-server-mock.png)

ამისათვის დააჭირეთ თულბარში Inspector-ს. მარჯვნივ ზემოთ ჩანს URL რომელსაც ტესტ მოკი უსმენს. ამ URL-ს შეგიძლიათ მიმართოთ სატესტო პროგრამებიდან ან ტქვენი ბრაუზერიდან. ქვემოთ ჩანს ყველა შესრულებული რევესტის და რესპონსების პროტოკოლი.



## CI & Deployment
