# Handle PUT and DELETE request

By default when you try to submit a `PUT` or `DELETE` http method via form submission, and you want to call the respective `@PUT` or `@DELETE` annotated methods in the Controller to handle the request. It does not hanppens.

There is a simple solution which can help us overcome this issue.

If you have used Spring MVC and I think you could there is a `HiddenMethodFilter` in the Spirng MVC. The implementation is not complex.

## Solution


1. Create a Filter to convert the request method to the target HTTP method.
2. Add a hidden field named `_method` in the submitted form,  which value is the target HTTP method.

## HiddenMethodFilter




 

## Source codes

1. Clone the codes from my github.com account.

    [https://github.com/hantsy/ee8-sandbox/](https://github.com/hantsy/ee8-sandbox/)
	
2. Open the **mvc** project in NetBeans IDE.
3. Run it on Glassfish.
4. After it is deployed and runging on Glassfish application server, navigate [http://localhost:8080/ee8-mvc/mvc/tasks](http://localhost:8080/ee8-mvc/mvc/tasks) in browser.

