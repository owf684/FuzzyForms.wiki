
# The Form class

The form class can be considered the FuzzyForms Brain. It handles all inputs and drawings of the form itself, buttons, label, entry fields, and combo boxes. It was designed to be fairly easy to use and implement.


## Implementing The Form Class

```python
import pygame
from form import Form
x = 10
y = 10
w = 100
h = 100
new_form = Form(x, y, w ,h)

```

In this example the Form class was imported. Its position and dimensions were defined with x, y, w, h before being assigned to variable new_form.

***

Now let's add a button

```python
new_form.add_button('b1','Button',0,0,100,25)
```

this will add a button to the form with the name 'b1' at 0, 0 relative to the forms' position. The button will contain the text 'Button'. The size of the button will be 100 pixels wide, 25 pixels tall. 

***

Now let's add a label

```python

new_form.add_label('l1','Hello, World', 125, 0, 12)

```

This will add a label to the form with the name 'l1. It will contain the text 'Hello, World'. It's position will be (125,0) relative to the form. The text will render with a font of 12.

***

Now let's add a combo box

```python

new_form.add_combo_box('cb1',0,100,100,25)

```

This will add a combo box to the form with the name 'cb1'. It's position will be (0,100) relative to the form. It's size will be 100 pixels wide, 25 pixels tall.

***

Now let's add an entry

```python

new_form.add_entry('e1',125, 100, 100, 25, 12)

```

This will add an entry to the form with the name 'e1'. It's position will be (125,100) relative to the form. It's size will be 100 pixels wide, 25 pixels tall. The text rendered in the entry field will have a font size of 12.



