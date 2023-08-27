# Toasts
![image](uploads/cf52a77bca57d34b097421dc4c85b1f4/image.png)

## How to add toasts
#### Creating a toast
To add a toast, you first must instantiate a Toast object through the Toaster interface, implemented with the builder pattern.
The body and header values are required with the ability to override the default values of other fields. The fields of a toast include:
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

Example of instantiating a toast object: ![image](uploads/a1c2e030e8561ed08de61caa54b9aff0/image.png)

#### Displaying the toast
To add the toast to our application, all you need to do is call the addToasts() method from any controller method and pass in any toasts you'd like to display to the user.

Update password post mapping example: ![image](uploads/8144a3c8b091b2b98739e1e95d55a226/image.png)

## Class Diagrams
![image](uploads/650865713866e12cd0b1dd33c2f7af03/image.png)


 