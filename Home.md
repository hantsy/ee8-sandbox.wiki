Welcome to the ee8-sandbox wiki!

## MVC 1.0(JSR371, cancelled)

**Update**: Unfortunately the Java EE export group decided to move MVC out of Java EE 8, and now it becomes a community based specification, more details please check the [JSR 371 specification page](https://jcp.org/en/jsr/detail?id=371).

~~MVC is a new specification which will be introduced in Java EE 8~~ (MVC is not part of Java EE 8 ) MVC is based on the existing JAXRS specification.

In the [Spring4 Sandbox](https://github.com/hantsy/spring4-sandbox/), I provided a simple **task board** sample to demonstrate Spring MVC with Apache Tiles, Thymeleaf, Freemarker etc.

In order to introduce the features of MVC 1.0, I will try to port this sample and use Java EE 8 MVC to reimplement it.

* [Getting started with MVC](https://github.com/hantsy/ee8-sandbox/wiki/mvc-getting-start)
* [Handling form submission](https://github.com/hantsy/ee8-sandbox/wiki/mvc-handle-form)
* [Exception handling and form validation](https://github.com/hantsy/ee8-sandbox/wiki/mvc-validation)
* [Processing PUT and DELETE methods](https://github.com/hantsy/ee8-sandbox/wiki/mvc-hidden-method)
* [Page navigation](https://github.com/hantsy/ee8-sandbox/wiki/mvc-page-nav)
* [MVC and CDI](https://github.com/hantsy/ee8-sandbox/wiki/mvc-cdi)
* [Security](https://github.com/hantsy/ee8-sandbox/wiki/mvc-security)
* [Bean parameter conversion](https://github.com/hantsy/ee8-sandbox/wiki/mvc-bean-conversion)
* [View engine](https://github.com/hantsy/ee8-sandbox/wiki/mvc-view-engine)

## JSF 2.3

JSF specification is updated in Java EE 8, JSF 2.3 is a maintained version. 

Compare to the previous 2.2, more effort focus on aligning with CDI specification. The advantage is more easy to use JSF with CDI in a Java EE 8 application, the disadvantage is the deeply integration with CDI will close doors to other DI container, such as Spring, you have to be stick on a old version. 

* [Java 8 DateTime support]()(TODO)
* [Websocket support](TODO)
* [UIData improvements](TODO)
* [Class level bean validation with f:valdiateWholeBean](TODO)
* [Inject support in Converter, Validator and Behavor](TODO)
* [CDI alginment](TODO)
* [EL: more implict objects](TODO)

## CDI 2.0(JSR365)

CDI reorganizes the specifications, and introduce Java SE platform support. 

* [Java SE support](TODO)
* [Event Priority](TODO)
* [Async Events](TODO)
* [Register Beans dynamicially](TODO)
* [Configurators and Intercept Producers](TODO)

## JPA 2.2 

Add more alignments with Java 8, such as Java 8 DateTime APIs.

* [Java 8 Datetime](TODO)
* [Stream Result](TODO)
* [CDI Alignments](TODO)

## JSON-B 1.0

(TODO)

## Bean Validation 2.0

(TODO)

## JAXRS 2.1

(TODO)

## Security API 1.0

(TODO)

 

