
# The Form class

The form class can be considered the FuzzyForms Brain. It handles all inputs and drawings of buttons, labels, entries fields, combo boxes, and the form itself. It was designed to be fairly easy to use and implement.

## Setup The Environment

```python
import pygame
from form import Form

pygame.init()
clock = pygame.time.Clock()
running = True
screen_width = 800
screen_height = 600
screen = pygame.display.set_mode((screen_width, screen_height))

```

This initializes pygame, creates the clock, and sets up the screen we will be drawing the form on.

***

## Implementing The Form Class

```python

x = 10
y = 10
w = 400
h = 400
new_form = Form(x, y, w ,h)
new_form.render = True

```

The Forms' position and dimensions were defined with x, y, w, h. Then it is assigned to variable new_form. We will also need to set it's render variable True

***

Now let's add a couple buttons

```python
new_form.add_button('b1','Pull from CB',25,200,100,25)
new_form.add_button('b2','Add Entry',275,100,100,25)
```

This will add two buttons to the form one will have the name 'b1'. Its' position will be at (25, 200) relative to the forms' position. The button will contain the text 'Pull from CB'. The size of the button will be 100 pixels wide, 25 pixels tall. 

The other button will have the name 'b2'.  Its' position will be at (275, 100). The button will contain the text Add Entry. The size of the button will be 100 pixels wide, 25 pixels tall.

***

Now let's add a label

```python

new_form.add_label('l1','Hello, World', 150, 200, 12)

```

This will add a label to the form with the name 'l1'. It will contain the text 'Hello, World'. Its' position will be (150,200) relative to the form. The text will render with a font of 12.

***

Now let's add a combo box and the first entry inside the combo box

```python

new_form.add_combo_box('cb1',25,100,100,25)
new_form.combo_boxes['cb1'].add_entry('Hello, World')

```

This will add a combo box to the form with the name 'cb1'. It's position will be (25,100) relative to the form. It's size will be 100 pixels wide, 25 pixels tall. The combo box's first entry will be 'Hello, World'

***

Now let's add an entry

```python

new_form.add_entry('e1',150, 100, 100, 25, 12)

```

This will add an entry to the form with the name 'e1'. Its' position will be (150,100) relative to the form. It's size will be 100 pixels wide, 25 pixels tall. The text rendered in the entry field will have a font size of 12.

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

***
What it looks like. Not pretty but functional. However, we have not yet established any behavior for these gui elements. Read along to learn how.

![Screen Shot 2023-12-13 at 5 34 16 AM](https://github.com/owf684/FuzzyForms/assets/35810446/bdc1ab41-df6c-4fae-a4fb-a3ccca7aa442)

# Implementing Behavior 

Before the main game loop we will be writing two functions. One function will add an entry to the combo box by pulling the text from the entry. The Second function will display what ever is selected in the combo box into the text field when a button is pressed.


## Function add_entry

```python
def add_entry():
    text = new_form.entries['e1'].get_text() # get text inside entry
    new_form.combo_boxes['cb1'].add_entry(text) # add text to combo box

new_form.buttons['b1'].connect(add_entry) # Every time the button b2 is pressed it will execute the add_entry function.

```

## Function display_cb

```python 
def display_cb():
    text = new_form.combo_boxes['cb1'].get_value() # get value inside combo box
    new_form.labels['l1'].set_text(text) # update label text

new_form.buttons['b1'].connect(display_cb) # Every time the button b1 is pressed it will execute the display_cb function
```

***
What it looks like
![Screen Shot 2023-12-13 at 5 51 23 AM](https://github.com/owf684/FuzzyForms/assets/35810446/fbff2e83-9dbc-4dd2-9f39-0ab92be13db7)


