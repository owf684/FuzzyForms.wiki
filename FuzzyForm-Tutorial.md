
# The Form class

The form class can be considered the FuzzyForms Brain. It handles all inputs and drawings of buttons, labels, entries fields, combo boxes, and the form itself. It was designed to be fairly easy to use and implement.


## Implementing The Form Class

```python
import pygame
from form import Form
x = 10
y = 10
w = 100
h = 100
new_form = Form(x, y, w ,h)
new_form.render = True

```

In this example the Form class was imported. Its position and dimensions were defined with x, y, w, h before being assigned to variable new_form. We will also need to set it's render variable True

***

Now let's add a button

```python
new_form.add_button('b1','Button',0,0,100,25)
```

this will add a button to the form with the name 'b1'. Its' position will be at (0, 0) relative to the forms' position. The button will contain the text 'Button'. The size of the button will be 100 pixels wide, 25 pixels tall. 

***

Now let's add a label

```python

new_form.add_label('l1','Hello, World', 125, 0, 12)

```

This will add a label to the form with the name 'l1'. It will contain the text 'Hello, World'. It's position will be (125,0) relative to the form. The text will render with a font of 12.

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

***
With the form setup we now need to setup the environment to update the form when our program is ran.

```python
pygame.init()
clock = pygame.time.Clock()
running = True
screen_width = 800
screen_height = 600
screen = pygame.display.set_mode((screen_width, screen_height))

```

This initializes pygame, creates the clock, and sets up the screen we will be drawing the form on.

***

Next we to create a dictionary that will capture certain events needed for the form. 

```python
events = {'TextInput': None,
          'KeyDown': None,
          'MouseWheel': None}

```

***

Now finally we will be implementing the main game loop
```python
while running:

    # clear screen
    screen.fill((0,0,0))

    # capture events TEXTINPUT, KEYDOWN, MOUSEWHEEL and store in events dictionary
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.TEXTINPUT:
            events['TextInput'] = event
        if event.type == pygame.KEYDOWN:
            events['KeyDown'] = event
        if event.type == pygame.MOUSEWHEEL:
            events['MouseWheel'] = event

    # call the update function for the new form
    # this will draw the form and update all the ui contained inside
    if new_form.render:
        new_form.update(screen, events)

    # clear events dictionary
    # if it is not cleared you will experience weird behavior. 
    events = {  'TextInput': None,
                'KeyDown': None,
                'MouseWheel': None}

    # update the screen
    pygame.display.flip()

    # FPS set to 120
    clock.tick(120) / 1000

```


