# Toasts

![image](uploads/cf52a77bca57d34b097421dc4c85b1f4/image.png)

## How to add toasts

#### Creating a toast

To create a toast you can use any concrete class implementing the `Toaster` interface e.g. `DefaultToaster`. The `Toaster` interface provides the structure for a builder pattern. The `DefaultToaster` can either be directly instantiated which is useful for creating many toasts at once (with assistance of the `Toaster.clean()` method), or you can use the static method `Toast.from(String header, String body)` to instantiate a one off `Toaster`. The attributes of the `toaster `Toaster` can be set using the builder methods (see [class diagrams](#class-diagrams) below) and then a `Toast` can be created using the `Toaster.bake()` method.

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