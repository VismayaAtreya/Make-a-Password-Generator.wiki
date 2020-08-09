Now, this is a huge page. We will discuss all the widgets of the window in detail. This is where you decide what the user sees! If you want more information on tkinter, use this [link](https://docs.python.org/3/library/tkinter.html) and get back later!

`6. start = tk.Tk()`

The `.Tk` attribute of tkinter is to create a tkinter window. However, this only creates the window and it won't be seen by the user yet. Hence, we can change its title and add widgets.

`7. start.title('Python Password Generator')`

The `.title` attribute of a tkinter window changes the window's title and accepts only one argument, a string.

`8. start.geometry('500x100')`

Now, the `.geometry` attribute changes the window's size. the string should contain the `'WIDTHxHEIGHT'`.

`9. opt = tk.IntVar()`

This here, is a tkinter variable that stores an integer value. We will be using this to check if the user has selected the checkbox to include numbers and special characters

`10. nums = tk.Checkbutton(start, text='Include Numbers and Special Characters', variable = opt)`

This is the variable for a tkinter `Checkbutton`, which is nothing but a checkbox, which you use in your daily To-Do list. The first argument, `start`, is the window in which the widget to be contained. It is often called the 'parent' of an widget, which is  called the 'child'. The second argument specifies the text that should be followed by the checkbox. The third argument specifies the variable in which the status should be stored. in this case, it is `opt`.

`11. length = tk.Spinbox(start, from_= 4, to=14)`

A tkinter `Spinbox` allows you to select from a fixed number of values. This spinbox will be used to choose the length of the password As before, the first argument specifies the parent frame. Here, the second argument specifies where the spinbox number should start from while the third argument specifies where it should end.

`12. label = tk.Label(start, text = 'Length of your password:')`

As you may know, a tkinter label displays text in a window. The first argument, as always, specifies the parent window, whereas the second argument specifies the text that should be displayed.

Now, let us move over the function where all the processing in the background happens