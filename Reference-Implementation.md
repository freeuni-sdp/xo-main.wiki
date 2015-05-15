**მნიშვნელოვანია!** ამ გვერდის გაცნობამდე წაიკითხეთ [[Technology]]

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
+ `pom.xml`
```xml
	<groupId>ge.edu.freeuni.sdp.xo</groupId>
	<artifactId>[YOUR MICROSERVICE ID]</artifactId>
	<packaging>war</packaging>
	<version>1.0</version>
	<name>[YOUR MICROSERVICE NAME]</name>
```
+ `src/main/webapp/WEB-INF/web.xml`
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

## Test

ტესტირებისათვის გამოიყენება Jersey Test Framework

```xml
<dependency>
	<groupId>org.glassfish.jersey.test-framework.providers</groupId>
	<artifactId>jersey-test-framework-provider-inmemory</artifactId>
</dependency>
```

იდეა მარტივია მეხსიერებაში ეშვება ვებ სერვერის მოკი. რექვესტები და რესპონსები რეალურად ქსელის საშუალებით არ
ტრანსპორტირდება, მაგრამ დანარჩენი ხდება ზუსტად ისე თითქოს აპლიკაცია რეალურ ვებ სერვისთან მუშაობდეს.

```java
@Test
public void get_list_expect_200_1_item() throws StorageException {

	FakeRepository.instance().clear();
	TaskDo task = createRandomTaskDo();
	TaskEntity entity = TaskEntity.fromDo(task);
	FakeRepository.instance().insertOrUpdate(entity);

	TaskDo[] result =
			target("todos")
			.request()
			.get(TaskDo[].class);

	assertEquals(1, result.length);
	assertEquals(task, result[0]);
}
```
ამ ტესტში Fake რეპოზიტორიში (რეალური რეპოზიტორი მუშაობს Azure-ის მიკროსერვისთან) ხდება ერთი ჩანაწერის დამატება.
შემდეგ ხდება `GET` მეთოდის გამძახება `todos`-ზე. ეს მეთოდი აბრუბეს ყველა ტასკს. ჩვენი მოლოდინია რომ ამ შემთხვევაში მხოლოდ ერთი ტასკი დაბრუნდება.

ტესტირებისათვის უნდა დაამოკოთ ყველა პარტნიორი მიკროსერვისების Proxy-ები.

შემდეგ შექმნათ თქვენი სერვისის სატესტო ვარიანტი:
```java
public class FakeTaskService extends TaskService {
	@Override
	public Repository getRepository() throws StorageException {
		return FakeRepository.instance();
	}
}
```
რომელიც თქვენი სერვისის სუბტიპია ოღონდ ნამდვილი პარტნიორების ნაცვლად მუშაობს მოკებთან.
ამის შემდეგ ქმნით სატესტო კლასს რომლის სუპერტიპია `JerseyTest`.

აკონფიგურირებთ მას ტქვენს სატესტო სერვერთან სამუშაოდ:
```java
@Override
protected Application configure() {
	return new ResourceConfig(FakeTaskService.class);
}
```
და ტესტებში აწარმოებთ რექვესტებს ისევე როგორც რეალურ კოდში `target` ინსტანსის საშუალებით, რომელიც თქვენი კლიენტია:
```java
Response actual =
				target("todos/" + id)
					.request()
					.get();
```
შემდეგ აანალიზებთ მიღებულ `Response`-ს
```java
assertEquals(
		Response.Status.CREATED.getStatusCode(),
		actual.getStatus());
```

## Service

სერვისი უნდა იდოს პაკეტში რომელიც დარეგისტრირებულ იქნა `web.xml`-ში იხ. ზემოთ.
სერვისი არის ფაქტიურად ჩვეულებრივი კლასი, ჩვეულებრივი მეთოდებით.


```java
@Path("todos")
@Consumes( { MediaType.APPLICATION_JSON})
@Produces( { MediaType.APPLICATION_JSON})
public class TaskService {

	@GET
	public List<TaskDo> read() throws StorageException {
		final ArrayList<TaskDo> result = new ArrayList<TaskDo>();
		for (TaskEntity entity : getRepository().getAll()) {
			result.add(entity.toDo());
		}
		return result;
	}
```

იმის მითითება თუ როგორ იქცევა კლასი როგორც ვებ სერვისი ხდება ანოტაციების საშუალებით.
მაგალითად კლასის ანოტაცია `@Path("todos")` მიუთითებს იმას თუ რა არის სერვისის URI.

მეთოდის ანოტაცია `@GET` მიუთითებს იმას რომ `read()` მეთოდის გამოძახება ხდება როდესაც `http://servername/webapi/todo`-ზე მოხდა `HHTP GET` ის გამოძახება.

ანოტაციის საშუალებით აგრეთვე მეთოდის პარამეტრის მნიშვნელობის მინიჭებაც არის შესაძლებელი URL დან.

```java
@PUT
@Path("{id}")
public TaskDo update(@PathParam("id") String id, TaskDo task) throws StorageException {
```

მეტი ინფორმაციისათვის იხილე: [JAX-RS Application](https://jersey.java.net/documentation/latest/jaxrs-resources.html)

## DO

მარტივი ტიპების როგორიცა `int`, `String` გარდა ვებ სერვისების საშუალებით საჭირო ხდება რთული მონაცემების სტრუქტურების გადაცემა.
ამ შემთხვევაში მათი მოდელირება ხდება კლასების საშუალებით. ტრანსპორტირებისას ისინი გარდაიქმნება JSON ფორმატში.
იმისათვის რომ JSON ფორმატში და პირიქით JSON-იდან Java კლასში გარდაქმნა ფუნქციონირებდეს გარკვეული წესები უნდა იქნას
დაცული - კლასი უნდა იყოს სერიალიზაბადი (Serializable).

```java
@XmlRootElement
public class TaskDo {

	@XmlElement
	private String text;

	@XmlElement
	private String id;

	public String getText() {
		return text;
	}

	public void setText(String text) {
		this.text = text;
	}

	public String getId() {
		return id;
	}

	public void setId(String id) {
		this.id = id;
	}
```

ეს კლასი აწარმოებს შემდეგ JSON-ს

```json
{
    "text": "Hello, world!",
    "id": "2c895acb-2d29-4ffc-863a-f599f5b1f39c"
  }
```

DO-ს შექმნა დაიყვანება სტანდარტული ბინის სეტერებისა და გეტერების დაწერაზე და მათ ანოტაციაზე.

**გაითვალისწინეთ** რომ ვებ მეთოდის ყოველ გამოძახებაზე სხვადასხვა ინსტანსს მიირებთ, ამიტომ DO-ების
შედარება თუ ხდება საჭირო უნდა მოახდინოთ `equals()` `hashCode()`-ის იმპლემენტაცია.

`List<DO>` მონაცემთა ტიპი ავტომატურად სერიალიზირდება `JSON Array`-ში:
```json
[
  {
    "text": "Hello, world!",
    "id": "2c895acb-2d29-4ffc-863a-f599f5b1f39c"
  },
  {
    "text": "Task 1",
    "id": "741340b7-1d03-45ac-a828-0d1430747b34"
  }
]
```

დამატებითი ინფორმაციისათვის იხ.: http://blog.bdoughan.com/2013/06/moxy-is-new-default-json-binding.html

## Entity

Entity არის DO-ს მაგვარი მონაცემთა კლასი, ის გამოიყენება მონაცემთა ბაზაში. ამ კონკრეტულ შემთხვევაში
Azure Table Storage-ში ჩანაწერის შესანახად. Entity-ს სუპერკლასია `TableServiceEntity`.
კლასს შეიძლება ქონდეს ნებისმიერი რაოდენობა სეტერებისა და გეტერების. საბოლოო ჯამში Entity-სგან
მზადდება JSON-ი რომელიც ბაზაში ინახება და წაკითხვისას კიდე ბაზიდან იკითხება JSON და სასურველი
კლასის ინსტანსი ივსება მონაცემებით (დესერიალიზაცია).

```java
public class CustomerEntity extends TableServiceEntity {
    public CustomerEntity(String lastName, String firstName) {
        this.partitionKey = lastName;
        this.rowKey = firstName;
    }

    public CustomerEntity() { }

    String email;
    String phoneNumber;

    public String getEmail() {
        return this.email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getPhoneNumber() {
        return this.phoneNumber;
    }

    public void setPhoneNumber(String phoneNumber) {
        this.phoneNumber = phoneNumber;
    }
}
```

მნიშვნელოვანი ვიცოდეთ რომ ნებისმიერ Entity-ს უნდა ქონდეს ორი განსაკუთრებული ველი,
რომელთა კომბინაცია უნიკალური უნდა იყოს. ეს ველები საძიებლად გამოიყენება.

მეტი ინფორმაციისათვის იხ.: http://azure.microsoft.com/en-us/documentation/articles/storage-java-how-to-use-table-storage/

მონაცემებთან მუშაობის მაგალითი იხ.: `package ge.edu.freeuni.sdp.todo.data`


## Deploy

ამ სურათზე მოყვანილია ჩვენს დეპლოიმენტის ყველ მონაწილე.

![Deployment big picture](deployment-big-picture.png)

`todo-core` ისეა კონფიგურირებული რომ ნებისმიერი ცვლილება ApiAry-ზე ავტომატურად კომიტდება
GitHub-ზე. Github-ზე კოდის ჩეკინის მერე გადის Build-ს და ტესტებს Travis-CI-ზე.
შემდეგ ავტომატური დეპლოიმენტი ხდება Heroku-ზე. Heroku-არის კლაუდის პროვაიდერი.
ჩვენი მიკროსერვისები იდება და იმუშავებს ჰეროკუში. მონაცემთა ბაზები შეინახება Windows Azure-ზე.

დეპლოიმენტის დასაკონფიგურირებლად საჭიროა ორი ფაილი:
<pre>
.travis.yml
Procfile
</pre>
წესით საკმარისი უნდა იყოს Heroku-ში დარეგისტრირება და ამ ორი ფაილის კონფიგურაციის
თქვენს მიკროსერვისზე მორგება და ყველაფერმა უნდა იმუშაოს.

დამატებითი ინფორმაციისათვის იხ.:

[Travis-CI Heroku Deployment](http://docs.travis-ci.com/user/deployment/heroku/)
[Heroku Deploy a Java Web Application That Launches with Jetty Runner](https://devcenter.heroku.com/articles/deploy-a-java-web-application-that-launches-with-jetty-runner)
