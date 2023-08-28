![image](uploads/cf52a77bca57d34b097421dc4c85b1f4/image.png)

## Contents
[[_TOC_]]

## Design decisions and Architecture
### Problems and Goals
When creating toasts, our main goal aside from notifying the user of an action, was to make toasts carry over between pages, similar to how they would act on a SPA such as React. However, unlike SPAs, we have to refresh the page and thus any toasts generated on one page would disappear on the next. Some other challenges we faced were:
- Toasts should Disappear after being displayed long enough
- Toasts should be easy to create
- Toasts generated for a logged in user should not be displayed for a logged out user
- Users logged in on the same account but on different computers should not get the same toasts.

### Solutions
#### Storage
In order to make toasts persist between pages, we needed to store the toasts somewhere when they were created and retrieve them each time the user fetches a page. The options we considered for this were
- On the browser
  - In cookies
  - In local storage
- In the database associated to the user
- In server side session storage
### Downsides of each method
- Cookies
  - Needs to be cleared when the user logs out and logs in
  - Must encode the toasts as json then again into url safe strings (and decode them in reverse when retrieving)
  - Only 4MB of storage which is quickly taken up as url encoding increases the size of stored toasts
- Local storage
  - Has to be explicitly cleared when the user logs out or logs in
  - Cannot set and remove items from it directly in spring, have to pass it into JavaScript first
  - Must encode toasts as json and decode it as json when going between JavaScript and JS
- Database
  - Toasts will appear for all users logged into the same account but we only want them to appear for a single session
  - Toasts would be fetched quite often and adds extra overhead on the database
- Server side session storage
  - Need to create session scoped beans
  - Need to force sessions to be created every time a user visits the application (instead of being created lazily)
  - Session scoped beans don't work well with multithreading (e.g. when running unit tests in parallel)

In the end, we decided to go with storing the toasts on server side sessions as it met our requirements for having the toasts unique to a session, being cleared when a user logs in or out, we don't need to encode any Java objects as JSON as we can create Toast Java objects and use them directly in thymeleaf, and we don't have a limitation on the size of Toasts and how much space they take up.

#### Implementation
To make toasts session based, a manager class ToastLoaf is defined as a session scoped bean in our main MvcConfiguration class. The toast manager class essentially serves as a wrapper around a HashMap that stores all the toasts for a given session and provides some logic for making sure that toasts are limited to the amount of hops/page changes they can be displayed on. This bean is injected into the ModelController which provides protected methods that the other controller classes can use to add toasts to the session they are operating in.

#### Patterns
To create toast objects which are displayed on the view, a builder class and pattern is used to make it easier to create toasts with different properties.

| <\<interface\>> Builder | <\<interface\>> Toaster                                |
| ----------------------- | ------------------------------------------------------ |
| + reset()               | + clean()|                                             |
| + stepA(...)            | + header(header: String): Toaster                      |
| + stepB(...)            | + body(header: String): Toaster                        |
| + stepC(...)            | + severityLevel(severityLevel: SeverityLevel): Toaster |
| + stepD(...)            | + bitesLeft(bitesLeft: int): Toaster                   |
| + stepE(...)            | + deleteTime(deleteTime: int): Toaster                 |
| + stepF(...)            | + displayTime(displayTime: int): Toaster               |
| + build()               | + bake(): Toast                                        |


| ConcereteBuilderA       | DefaultToaster                                         |
| ----------------------- | ------------------------------------------------------ |
| + reset()               | + clean()|                                             |
| + stepA(...)            | + header(header: String): Toaster                      |
| + stepB(...)            | + body(header: String): Toaster                        |
| + stepC(...)            | + severityLevel(severityLevel: SeverityLevel): Toaster |
| + stepD(...)            | + bitesLeft(bitesLeft: int): Toaster                   |
| + stepE(...)            | + deleteTime(deleteTime: int): Toaster                 |
| + stepF(...)            | + displayTime(displayTime: int): Toaster               |
| + build()               | + bake(): Toast                                        |

## How to add toasts

#### Creating a toast

To create a toast you can use any concrete class implementing the `Toaster` interface e.g. `DefaultToaster`. The `Toaster` interface provides the structure for a builder pattern. The `DefaultToaster` can either be directly instantiated which is useful for creating many toasts at once (with assistance of the `Toaster.clean()` method), or you can use the static method `Toast.from(String header, String body)` to instantiate a one off `Toaster`. The attributes of the `Toaster` can be set using the builder methods (see [class diagrams](#class-diagrams) below) and then a `Toast` can be created using the `Toaster.bake()` method.

When creating a toast, the body and header values are required and optionally, the default values of the other fields can be overridden. The fields of a toast include:

- header
  - The message to be displayed in the header of the toast
- body
  - The text to go inside the body of a toast
- severityLevel
  - This sets the toasts' colour and follows the bootstrap colour variables.
  - Default: SUCCESS
- bitesLeft
  - The number of pages to switch to before the toast is deleted.
  - Default: 3
- displayTime
  - Sets the total time for the toast to be displayed on the user's end in milliseconds.
  - Default: 6000
- deleteTime
  - Sets the time a toast should be deleted from the session in milliseconds.
  - Default: 4000

Example of instantiating a toast object:

```plaintext
Toast badTokenToast = Toast
        .from("Invalid Link", "Your account confirmation link has expired, please register again.")
        .severityLevel(SeverityLevel.DANGER)
        .bake();
```

#### Displaying the toast

To display the toast on our application, all you need to do is call the `addToasts()` method within any controller method and pass in any amount of toasts you'd like to display to the user. The `addToasts()` method is defined in the `modelController.java` class, therefore the controller you wish to add the toast in must extend the model controller.

Update password post mapping example: ![image](uploads/8144a3c8b091b2b98739e1e95d55a226/image.png)

## Class Diagrams

![image](uploads/650865713866e12cd0b1dd33c2f7af03/image.png)