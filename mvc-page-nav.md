#Page navigation

As introduced the feature pieces of the MVC specification, we have navigated most of views in before posts. In fact, when you desgin a website, you should have a plan for the page navigation among all views.

## High level page navigation.

1. When the appliation starts, it display the task list view.
2. User can create a new task, the task creating view is displayed.
3. When user input the task title and description, submit the form.
	* If the task is submitted successfully, return the main task list view. The new created task should be in the list.
	* If the task form data is invalid, show the validation errors.
4. User can edit the new created task by click edit icon.
    * It will read the task from database and fill the existing data into form fields
	* The submission progress is similiar with the new task subflow described in above 3.
5. User can update the task status(TODO to DOING, or DOING to DONE). When the status is changed, return to the task list.
6. User can delete the DONE task. When it is deleted, return to the task list.

![]()

## View path desgin plan

|Path|HTTP Method|View page|Descritption|
|---|---|---|---|---|
|/tasks|GET|tasks.jspx| Task list view|
|/tasks/new| GET| add.jspx| Display new creating task view|
|/tasks| POST| redirect:tasks| Submit task form and redirect to task list view|
|/tasks/{id}/edit| GET| edit.jspx| Display edit task view|
|/tasks/{id}| PUT| redirect:tasks| Submit task form, update task, and redirect to task list view|
|/tasks/{id}| DELETE| redirect:tasks| Submit task form, delete task, and redirect to task list view|
|/tasks/{id}/status| PUT| redirect:tasks| Submit task form, update task status, and redirect to task list view|

## Source codes

1. Clone the codes from my github.com account.

    [https://github.com/hantsy/ee8-sandbox/](https://github.com/hantsy/ee8-sandbox/)
	
2. Open the **mvc** project in NetBeans IDE.
3. Run it on Glassfish 4.1.1.
4. After it is deployed and runging on Glassfish application server, navigate [http://localhost:8080/ee8-mvc/mvc/tasks](http://localhost:8080/ee8-mvc/mvc/tasks) in browser.
5. Click the **Add Task** button and try to create a new task.

![https://github.com/hantsy/ee8-sandbox/wiki/mvc-new-task.png](https://github.com/hantsy/ee8-sandbox/wiki/mvc-new-task.png)
