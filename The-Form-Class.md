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
handles position of the form

### Form Dimensions (self.w, self.h)
handles dimensions of the form
 
### Form Rect (self.rect, self.back_rect) 
self.rect is drawn over self.back_rect to create the illusion of a window with borders.

### Form color (self.color,self.back_color)
self.color determines the form color. 
self.back_color determines the border color

### Button Dictionary (self.buttons)
This is a dictionary that stores the names and button objects of the form.

### Label Dictionary (self.labels)
This is a dictionary that stores the names and label objects of the form.

### Combo Box Dictionary  (self.combo_boxes)
This is a dictionary that stores the names and combo box objects of the form.

### Entry Dictionary (self.entries)
This is a dictionary that stores the names and entry objects of the form.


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

***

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

***

### add_label
```python
    def add_label(self, label_name, text, x, y, font_size):
```
#### Purpose
Adds a new label to the self.labels dictionary

#### Arguments

label_name : This is the name or key of the label. This is how the label is accessed. self.labels[label_name]

text : This is the text displayed inside the label

x, y : This is the position of the label relative to the form

font_size : this is the font size of the label's text

***

### add_entry
```python
def add_entry(self, entry_name, x, y, w, h, font_size)
```
#### Purpose
Adds a new entry to the self.entries dictionary

#### Arguments
entry_name : This is the name or key of the entry. This is how the label is accessed. self.entries[entry_name]
x, y : This is the position of the entry
w, h : This is the width and height of the entry 
font_size : This is the size of the font size of the text inside the entry 

***

### add_combo_box
```python
def add_combo_box(self, combo_box_name, x, y, w, h)
```
#### Purpose
Adds a combo box to the self.combo_boxes dictionary

#### Arguments
combo_box_name : This is the name or key of the combo box. This is how the combo box is accessed. self.combo_boxes[combo_box_name]
x, y : This is the position of the combo box
w, h : This is the width ad height of the combo box

***

### check_boundaries 
```python
def check_boundaries(self, x, y, w, h)
```
#### Purpose
This is a helper function that checks the ui elements position in relation to it's size and the forms position and size. It returns an x and y position. If the ui element is out of the forms boundary it will correct the x and y position, so that no ui elements will render outside of the form. 

**Not intended for public use. **

#### Arguments
x, y : The position of the ui element
w, h : The width and height of the ui element

***