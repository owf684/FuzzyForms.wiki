# The Form Class

## Data Members
```python
self.x = x 
self.y = y
self.w = w
self.h = h
self.rect = pygame.Rect(x, y, w, h)
self.back_rect = pygame.Rect(x - 4, y - 4, w + 8, h + 8)
self.render = False
self.color = (60, 60, 60)
self.back_color = (40, 40, 40)
self.buttons = {}
self.labels = {}
self.combo_boxes = {}
self.entries = {}
```
### Form Position (self.x, self.y)
> handles position of the form

### Form Dimensions (self.w, self.h)
> handles dimensions of the form
 
### Form Rect (self.rect) 
> self.rect is drawn over self.back_rect to create the illusion of a window with borders.

### Form color (self.color,self.back_color)
> self.color determines the form color. self.back_color determines the border color

### Button Dictionary (self.buttons)
> This is a dictionary that stores the names and button objects of the form.

### Label Dictionary (self.labels)
> This is a dictionary that stores the names and label objects of the form.

### Combo Box Dictionary  (self.combo_boxes)
> This is a dictionary that stores the names and combo box objects of the form.

### Entry Dictionary (self.entries)
> This is a dictionary that stores the names and entry objects of the form.


## Class Functions
### update
```python
 def update(self, screen, events):
```
#### Purpose 
Draws the form and updates all the UI objects (labels, buttons, combo boxes, and entries)

#### Arguments
screen : A surface created by calling the pygame method pygame.display.set_mode((w,h))

events : A dictionary of pygame events necessary for capturing user input. Should contain events pygame.MOUSEWHEEL, pygame.TEXTINPUT, and pygame.KEYDOWN

### add_button
```python
 def add_button(self, button_name, text, x, y, w, h)
```
#### Purpose
 Adds a new button to the self.buttons dictionary

#### Arguments

button_name : This is the name or key of the button. This is how the button is accessed. self.buttons[button_name]

text : This is the text displayed inside the button

x, y : This is the x and y position of the button relative to the form.

w, h : This is the width and height of the button

### add_label
```python
    def add_label(self, label_name, text, x, y, font_size):
```
  
