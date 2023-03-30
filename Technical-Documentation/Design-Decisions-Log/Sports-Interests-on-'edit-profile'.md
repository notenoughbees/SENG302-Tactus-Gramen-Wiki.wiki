Design #1: Have a dropdown list of sports. After this design was implemented, I realised that having a dropdown is a bad idea because there will end up being a massive number of sports saved in the database - especially since users can add their own sports - so it would become practically impossible to scroll through the list of sports in the dropdown.
The dropdown supports multi-selection and adding a custom sport though, which are required features.
![sports-interests-wireframe-1](uploads/2aa25ff32d219e1f723bdfb46909900e/sports-interests-wireframe-1.jpg)



Design #2: Replace the dropdown with a search box, so users can type in the sport they want to do rather than have to scroll through a massive dropdown list. Here, only the sports that match the search string get displayed in the list as autofill suggestions, rather than all existing sports.
![sports-interest-wireframe-2](uploads/10f43324c20e53e9857bf7176e411ba2/sports-interest-wireframe-2.jpg)
This design also allows multi-selection and selecting a custom sport. Since there is no longer a dropdown list of all sports, the checkboxes for the mult-selection are no longer inside the sports list. Instead, checkboxes labelled with the sport name will appear above the list once the user clicks on an item in the list. These checkboxes let the user easily see which sports they have currently selected, rather than having to scroll through a large list of all sports to check which ones are selected. Clicking on a checkbox will deselect it and remove it from the page.

Custom sports can be added by typing in the desired sport name. The list will include an option to add the currently-typed name as a new sport, which the user can just click, and then the checkbox gets created like for already existing sports. 