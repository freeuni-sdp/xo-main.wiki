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

* ბრაუზერით შედით გვერდზე: http://freeuni-sdp-todo.herokuapp.com/
* მოსინჯეთ აპლიკაცია. შეგიძლიათ ტაკსების დამატება, რამოდენიმეს მონიშვნა წაშლა თუ შეცვლა.
* თუ იყენებთ Chrome-ს Developer tool-ის ჩასართავად დააჭირეთ F12. სხვა ბრაუზერებსაც აქვთ შესაბამისი საშუალებები იხ [Finding the Development Tools](http://devtoolsecrets.com/secret/general-finding-the-development-tools.html). აქ chrome-ის მაგალითი მოგვყავს:
* აირჩიეთ Network ტაბი გაგზავნილი და მიღებული პაკეტების სანახავად. დაამატეთ ტასკი ან ჩაატარეთ რაიმე სვა მოქმედება. დაინახავთ მინიმუმ ორ ჩანაწერს, ერთი არის ჩვენი ბრაუზერის მიერ გაგზავნილი რექვესტი, მეორე მიღებული რესპონსი.
![Demo request and response](demo-request-response.png)

* აირჩიეთ ერთ-ერთი პაკეტი, მაგალითად reponse-ი. მარჯვნივ გამოჩენილი ტაბების საშუალებიტ შეგიძლიათ პაკეტის დეტალები ნახოთ. მაგალითად პაკეტის Content-ი ან მისი Header-ი.

![Demo response content](demo-resonse-content.png)

* თქვენ თვითონაც შეგიძლიათ მარტივი რექვესტის დაგენერირება. ამისათვის გადაერთეთ cloud storage-ზე.
![Demo switch to cloud](demo-switch-to-cloud.png)
დაამატეთ რაიმე ახალი ტასკი. ამოაკოპირეთ ამ ტასკის id.
![Demo copy task id](demo-copy-id.png)

* გახსენით ახალი ბრაუზერის ტაბი და შეიყვანეთ რექვესტის URL-ი

<pre>
http://freeuni-sdp-todo.herokuapp.com/webapi/todos/{YOUR COPIED ID HERE}
</pre>

შედეგად მიიღებთ response-ს JSON ფორმატში.

![Demo custom request](demo-custom-request.png)

##API
ამ სერვისის API დოკუმენტირებულია API Blueprint-ის საშუალებით, ApiAry სერვისის საშუალებით.

* დაათვალიერეთ დოლუმენტაცია http://docs.todocore.apiary.io/#
მონახეთ მეთოდების სია მოკლე აღწერით. აირჩიეთ პირველი მეთოდი.

![Api example methods](api-example-methods.png)

* გადაერთეთ Console რეჟიმში Console ან Try ღილაკის საშუალებით.

![Api example try](api-example-try.png)


* გამოიძახეთ მეთოდი და ნახეთ შედეგი. მიაქციეთ ყურადრება რომ მეთოდის გამოძახება ხდება რეალურ სერვერზე. ანუ რექვესტი იქმნება ავტომატურად სპეციფიკიაციის საფუძველზე.

![Api example call](api-example-call.png)

* იმ შემთხვევაში თუ რეალური სერვერი ჯერ არ არის მზად ექსპერიმენტების ჩატარება შესაძლებელია სერვერის მოკთან რომელიც სპეციფიკაციის საფუძველზე ავტომატურად დაგენერირდა.

![Api example server mock](api-example-server-mock.png)

ამისათვის დააჭირეთ თულბარში Inspector-ს. მარჯვნივ ზემოთ ჩანს URL რომელსაც ტესტ მოკი უსმენს. ამ URL-ს შეგიძლიათ მიმართოთ სატესტო პროგრამებიდან ან ტქვენი ბრაუზერიდან. ქვემოთ ჩანს ყველა შესრულებული რევესტის და რესპონსების პროტოკოლი.

## Maven
რათქმაუნდა მიკროსერვისის პროექტის შესაქმნელად შეგიძლიათ გამოიყენოთ სტანდარტული ტემპლეიტი, მაგრამ საიმარტივისათვის გირჩევთ აიღოთ და გადააკეთოთ [todo-core](https://github.com/freeuni-sdp/todo-core) -პროექტი.  (Bot კლიენტის შესაქმნელად შესაბამისად [todo-clinet](https://github.com/freeuni-sdp/todo-client)).

სასურველია დაახლოებით იცნობდეთ გამოყენებულ კომპონენტებს:
* [Jersey](https://jersey.java.net/) ვებ სერვისების შესაქმნელი ფრეიმვორკი
```xml
			<dependency>
				<groupId>org.glassfish.jersey</groupId>
				<artifactId>jersey-bom</artifactId>
				<version>${jersey.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
```
* [Jetty](http://eclipse.org/jetty/) ძალზე მსუბუქი ვებ სერვერი - მტავარი უპირატესობა ტესტირებადობა
```xml
			<groupId>org.mortbay.jetty</groupId>
			<artifactId>jetty-runner</artifactId>
		        <version>7.5.4.v20111024</version>
			<destFileName>jetty-runner.jar</destFileName>
```
* [Azure table storage](https://msdn.microsoft.com/en-us/library/azure/dd179423.aspx) მონაცემების შეანხვა ხდება Azure მიკროსერვისის საშუალებით.
```xml
		<dependency>
			<groupId>com.microsoft.windowsazure.storage</groupId>
			<artifactId>microsoft-windowsazure-storage-sdk</artifactId>
			<version>1.1.0</version>
		</dependency>
```
### რა უნდა შეცვალოთ გადაკოპირებულ პროექტში?
+ ცხადია პროექტის დასახელება, ფაილების, ფოლდერების სახელები და ა.შ.
+ pom.xml
```xml
	<groupId>ge.edu.freeuni.sdp.xo</groupId>
	<artifactId>[YOUR MICROSERVICE ID]</artifactId>
	<packaging>war</packaging>
	<version>1.0</version>
	<name>[YOUR MICROSERVICE NAME]</name>
```
+ src/main/webapp/WEB-INF/web.xml
```xml
	<servlet>
		<servlet-name>todo-core microservice</servlet-name>
		<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
		<init-param>
			<param-name>jersey.config.server.provider.packages</param-name>
			<param-value>ge.edu.freeuni.sdp.xo.[YOUR PACKAGE];com.fasterxml.jackson.jaxrs.json</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>[SOME CLEVER NAME]</servlet-name>
		<url-pattern>/webapi/*</url-pattern>
	</servlet-mapping>
```
+ **ძალზე მნიშვნელოვანია** პირველ ეტაპზე თუ გადააკოპირებთ წაშალეთ ფაილები:
<pre>
.travis.yml
Procfile
</pre>
ეს ფაილები საჭიროა მხოლოდ CI-სა და Deployment-ისათვის და აზრი აქვს მას შემდეგ რაც პროექტი გამართულია.


## CI & Deployment