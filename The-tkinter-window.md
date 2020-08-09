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

