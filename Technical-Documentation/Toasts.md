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

### Creating a toast (Server side)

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

```java
Toast badTokenToast = Toast
        .from("Invalid Link", "Your account confirmation link has expired, please register again.")
        .severityLevel(SeverityLevel.DANGER)
        .bake();
```

#### Displaying the toast (Sever side)

To display the toast on our application, all you need to do is call the `addToasts()` method within any controller method and pass in any amount of toasts you'd like to display to the user. The `addToasts()` method is defined in the `modelController.java` class, therefore the controller you wish to add the toast in must extend the model controller.

Update password post mapping example: ![image](uploads/8144a3c8b091b2b98739e1e95d55a226/image.png)

### Creating a toast (Client side/JS)
All JavaScript components required to create and display toasts using client side JavaScript is contained within the /javascript/toast.js module. This module is imported on all pages (assuming that all pages contain the header fragment).

To start off, if you want to create a toast within another JavaScript file which is then imported into the page which you want to create the toast on, then your module must import the required components which are exported from the toast.js module. To do this you must first import your new JS file into the desired page declared as a JavaScript "module".
1. Import your new JS module in the header of the page you want it in (below the default header imports).
```html
<head>
    <th:block th:insert="~{fragments/global/header.html :: headerContent}"></th:block>
    <script defer type="module" th:src="@{/javascript/garminActivityLink.js}"></script>
</head>
```

2. Import `Toast` class and `toastManager` instance into your new JS module. Make sure the import is at the top of the file.
```javascript
import { Toast, toastManager } from "./toasts.js";
```

3. Create a new JavaScript Toast object. Note that there are [optional parameters](#javascript-toast-options) (which have default values) to this object, but the "required" ones are `header` and `body`
```javascript
const myNewToast = new Toast({
                    header: "This is a toast header",
                    body: "This is a toast body",
                });
```

4. Display the toast on the screen by adding it to the `toastManager`.
```javascript
toastManager.add(myNewToast);
```

5. And thats it, by adding the new toast to the `toastManager`, it is automatically persisted to the server side client session via a post request and thus has the exact same features as toasts created on the server side e.g. persisting between pages and disappearing after a given amount of time.

### JavaScript Toast Options
When creating a JavaScript toast, the toast can either be instantiated directing using the constructor method, or by using the static `Toast.from` method which takes in a HTMLDivElement corresponding to the root DOM element of a toast in HTML. Note that this element must have an id, a header div (class name), body div (class name), toast-timer div (class name) "data-popped" attribute, "data-delete-delay" attribute, and "data-delay" attribute. However, it is not recommended to use this static method and to just instantiate the Toast class using the constructor.

When using the constructor, a JS object is passed in to allow for default parameters. This means that not all fields of the object are required to be passed in, only the header and body of the toast. The id value should **never** be passed in directly. This is automatically generated when creating a client side toast.
For example:
`const toast = new Toast({header: "toast header", body: "toast body"});`
is all that is required.

The full range of arguments consist of:
- **toastEl**: HTMLDivElement
  - root toast element
  - should not be passed in
  - used by Toast.from(rootEl)
- **id**: number
  - should not be passed in
  - only used by toastManager class
- **header**: string
  - required
- **body**: string
  - required
- **hasBeenDisplayed**: boolean
  - should not be passed in
- **severityLevel**: string
  - optional
  - default "success"
  - same options as the SeverityLevel Java enum
- **deleteDelay**: number
  - optional
  - default 4000
  - amount of time to wait until deleting the toast from the client's session
- **displayDelay**: number
  - optional
  - default 6000
  - amount of time to display the toast for

## Class Diagrams

![image](uploads/650865713866e12cd0b1dd33c2f7af03/image.png)
