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
# The Button Class
## Data Members
```python
self.x = x
self.y = y
self.w = w
self.h = h
self.rect = pygame.Rect(x, y, w, h)
self.back_rect = pygame.Rect(x - 2, y - 2, w + 4, h + 4)
self.unselected_color = (40, 40, 40)
self.hover_color = (70, 70, 70)
self.selected_color = (80, 80, 80)
self.text = text
self.font_size = 12
self.font = pygame.font.Font(None, self.font_size)
self.font_color = (255, 255, 255)
self.text_image = self.font.render(self.text, 1, self.font_color)
self.text_rect = pygame.Rect(x + w / 2 - self.text_image.get_width() / 2,
                                     y + h / 2 - self.text_image.get_height() / 2
                                     , w
                                     , h)
self.linked_function = None
self.function_triggered = False
self.button_pressed = False
self.hover = False
```
### Button Position (self.x ,self.y)
This is used to position the button relative to the form.

### Button Dimension (self.w, self.h)
This is defines the size of the button.

### Button Rect (self.rect)
This is the buttons rect. It is used for detecting mouse collisions

### Button Colors (self.unselected_color, self.hover_color, self.selected_color)
self.unselected_color is the normal color of the button

self.hover_color is the color of the button when the mouse is hovering over it

self.selected color is the color of the button when it is clicked

### Button Text (self.text)
This is the text inside the button

### Button Font (self.font_size, self.font, self.font_color)
self.font_size is the size of the Button Text

self.font is a pygame font object used to render text into surfaces 

self.font_color is the color of the Button Text

### Text Image (self.text_image)
This stores the image rendered from the Button Text. This is used to draw the Button Text.

### Text Rect (self.text_rect)
This is used to position the Text Image. It's position x and y are calculated so that the text is centered inside the button.

### Linked Function (self.linked_function)
This stores the function that the button will execute when pressed

### Function Triggered (self.function_triggered)
This variable is used to keep track of when the linked function is called. It helps prevent the chronic execution of a function while the button is pressed.

### Button Pressed (self.button_pressed)
This variable is used to keep track of button presses. It's used to trigger functions and change the color of the button to the pressed color.

### Hover (self.hover)
This variable is used for detecting the mouse collision. It's used to change the color of the button to the hover color. 

## Class Functions

### update
```python
def update(self, screen)
```
#### Purpose 
This function calls helper functions for input detection, linked function calls, and button drawing.
#### Arguments
screen :  A surface created by calling the pygame method pygame.display.set_mode((w,h))

***

### detect_input
```python
def detect_input(self):
```
#### Purpose 
This is a helper function that monitors the mouse position and buttons. It sets relevant flags true or false which determine button behavior.

**Not intended for public use**

#### Arguments
None | Accesses class members 

***

### trigger_function
```python
def trigger_function(self)
```
#### Purpose
This is a helper function that triggers the linked function if any exist. 

**Not intended for public use**
#### Arguments
None | Accesses class members

***

### draw
```python
def draw(self, screen)
```
#### Purpose
This is a helper function that draws the button.

**Not intended for public use**
#### Arguments
screen : A surface created by calling the pygame method pygame.display.set_mode((w,h))

***

### set_text
```python
def set_text(self,text_input)
```
#### Purpose
This function sets the text of the button. Can be called anytime after the button is created. 

#### Arguments
text_input : The text that will be displayed inside the button

***

### connect
```python
def connect(self, function)
```
#### Purpose
This function stores whatever function you pass to it in class member linked function.

#### Arguments
function : This is the function that will be called when the button is pressed. The argument must be a function. 

***

# The Label Class
## Data Members
```python
self.x = x
self.y = y
self.font_size = font_size
self.text = text
self.rect = pygame.Rect(x, y, 0, 0)

self.font_color = (255, 255, 255)
self.font = pygame.font.Font(None, font_size)
self.text_image = self.font.render(self.text, 1, self.font_color)
```
### Label Position (self.x , self.y)
These variables determine the position of the label

### Label Font (self.font_size, self.font_color, self.font)
self.font_size will determine the font size of the text

self.font_color will determine the color of the text

self.font is a pygame font object that is used to render text into surfaces

### Text (self.text)
This variable store the text displayed by the label

### Text Image (self.text_image)
This variables stores the self.text surface created by self.font. This is used to draw the text on the screen

### Rect (self.rect)
This variable stores the position of the label

## Class Functions

### update
```python
def update(self, screen)
```
#### Purpose
This function calls a helper function to draw the label

#### Arguments
screen : A pygame surface object created by calling pygame.display.set_mode((w,h))

***

### draw
```python
def draw(self, screen)
```
#### Purpose
This function blits the text_image surface to the screen

#### Arguments
screen : A pygame surface object created by calling pygame.display.set_mode((w,h)). Used to blit the text image

***

### set_text
```python 
def set_text(self, input_text)
```
#### Purpose
This function sets the text of the label

#### Arguments
input_text : This variable will be text displayed by the label

***

# The Entry Class

## Data members
```python
self.x = x
self.y = y
self.w = w
self.h = h
self.rect = pygame.Rect(x, y, w, h)
self.color = (125, 125, 125)
self.selected_color = (80, 80, 80)
self.active_color = self.color
self.back_color = (50, 50, 50)
self.back_rect = pygame.Rect(x - 2, y - 2, w + 4, h + 4)
self.active = False
self.input = ''
self.cursor = '|'
self.font_color = (255, 255, 255)
self.font_size = font_size
self.font = pygame.font.Font(None, font_size)
self.event = None
self.start_tick_recorded = False
self.start_tick = 0
self.add_cursor = False
```

### Entry Position (self.x , self.y)
This will determine the position of the entry.

### Entry Dimensions (self.w, self.h)
This will determine the size of the entry.

### Rects (self.rect, self.back_rect)
self.rect will store the position and dimensions of the entry. This is used to draw the entry.

self.back_rect is drawn underneath the self.rect and creates the illusion of borders.


### Entry Colors (self.color, self.selected_color, self.active_color, self.back_color)
self.color is the color of the entry in its normal state

self.selected_color is the color of the entry when it is selected

self.active_color this stores the color determined by then entry's state and is used to draw the color of the rect.

self.back_color is the color of the border

### Active (self.active)
This variable is used to track whether the entry is active. 

### Input (self.input)
This variable stores the user input.

### Cursor (self.cursor)
This determines what the cursor looks like. Its '|' by default.

### Fonts (self.font_color, self.font_size, self.font)
self.font_color is the color of the text inside the entry field

self.font_size determines the font of the text inside the entry field

self.font is a pygame font object used to render text into surfaces

### Event (self.event)
This stores the events dictionary 

### Tick (self.start_tick_recorded, self.start_tick)

self.start_tick_recorded is a boolean that is used to keep track of ticks passed

self.start_tick is the tick recorded when the time is start or reset. 

### Add Cursor (self.add_cursor)
This is a boolean that determines when the cursor is add to the input text

## Class Functions

### update
```python
def update(self, screen, events)
```
#### Purpose
This function calls helper functions for getting input, handling cursor, and drawing the entry

#### Arguments
screen : The surface the entry will be drawn on
events : The event dictionary that will be used to detect TEXTINPUT and KEYDOWN events

***

### get_input
```python
def get_input(self)
```
#### Purpose 
This function tracks mouse position and buttons and is used to determine whether the entry is active.

**Not intended for public use**
#### Arguments
None | Accesses class members

***

### handle_input
```python
def handle_input_events(self)
```
#### Purpose 
If the entry is active this function is called and monitors events TEXTINPUT and KEYDOWN. Depending on the event the class member input is mutated. 

**Not intended for public use**

#### Arguments
None | Accesses class members

***

### draw
```python
def draw(self, screen)
```
#### Purpose
This function draws the entry
**Not intended for public use**

#### Arguments
screen : used to blit text and draw rects

***

### handle_cursor
```python
def handle_cursor(self)
```
#### Purpose 
This function times the cursor display rate. It is responsible for adding and removing the cursor from class memeber input.
**Not intended for public use**
#### Arguments
None | Accesses data members

***

### get_text
```python
def get_text(self)
```
#### Purpose
This function returns whatever text is inside the entry field.

#### Arguments
None | Accesses data members.

***

# The Combo Box Class
## Global Values
```python
global ENTRY_IMAGE
ENTRY_IMAGE = 0
global RECT
RECT = 1
global VALUE
VALUE = 2
global COLOR
COLOR = 3
global DIRECTORY
DIRECTORY = 4
```
These globals are used to access an entry tuple. entry[IMAGE][RECT][VALUE][COLOR][DIRECTORY]
## Data Members
```python
self.entries = list()
self.show_entries = False
self.font = pygame.font.Font(None, 18)
self.font_color = (255, 255, 255)
self.position = Vector(x, y)
self.sensing_rect = pygame.Rect(x, y, width, height)
self.combo_box_color = (100, 100, 100)
self.entry_selected_color = (50, 50, 50)
self.entry_unselected_color = (100, 100, 100)
self.y_gap = 0
self.selected_index = 0
self.width = width
self.height = height
self.render = True

self.scroll_value = None
self.is_scrolling = False
self.scroll_value_copied = False
self.scroll_timer_started = False
self.start_ticks = None
self.time_elapsed = 0
self.scroll_entry = None
self.scroll_entry_copied = False
self.left_click_latch = False
self.scroll_up_buffer = list()
self.scroll_down_buffer = list()
self.scroll_offset_y = 0

```
### Combo Box Position (self.position)
This is a vector object that stores the x and y position of the combo box

### Combo Box Dimensions (self.width, self.height)
This determines the width and height of the combo box

### Sensing Rect (self.sensing_rect)
This is the rect used to detect user activity when the comb box is not active. It's position and size are determined by the init arguments x, y, width, height

### Entries (self.entries)
This variable stores a list of tuple entries. 

### Show Entries (self.show_entries)
This variable determines whether the combo box shows its entries

### Font (self.font, self.font_color)
self.font is a pygame font object that is used to render text into surfaces

self.font_color determines the color of the text inside the comb boxes

### Colors (self.combo_box_color, self.entry_selected_color, self.entry_unselected_color) 
self.combo_box_color is not used. Needs to be removed

self.entry_selected_color is the color of the entry when the mouse hovers over it

self.entry_unselected_color is the color of the entry when no user input detected

### Y Gap (self.y_gap)
This variable is used to track the height offset of the entries. Everytime an entry is added the y_gap variable is incremented by the height of the combo box/entry. Without this y_gap the entries could not be drawn one after another in a vertical line

### Selected Index (self.selected_index)
This variable tracks which entry is selected

### Render (self.render)
This variable is no longer used needs to be removed

### Horizontal Scrolling Variables
self.scroll_value is used to store a deepcopy value of the entry being stored. 

self.is_scrolling is used to track whether in entry is scrolling

self.scroll_value_copied is used to determine whether the entry value needs to be copied

self.scroll_timer_started is used to determine whether the timer has started

self.start_ticks is set whenever the time is started or reset

self.time_elapsed is used to track how much time has passed

self.scroll_entry is used to store a copy of the entry to be scrolled

self.scroll_entry_copied is used to track whether the scroll_entry has been copied

### Left Click Latch (self.left_click_latch)
This variable is used keep the mouse from clicking and chronically executing

### Vertical Scrolling Variables 
self.scroll_up_buffer is not used. Needs to be removed

self.scroll_down_buffer is used to keep track of entries being popped out of the self.entries list

self.scroll_offset_y is used to track the height lostt when the entries are popped off. used to shift every entry upwards to display the rest of the entries. 

## Class Functions

### update
```python
def update(self, screen, events)
```

#### Purpose
This determines show_entries state and calls helper functions for scrolling entries and drawing the combo box


#### Arguments
screen : A surface that is used to draw the combo box

events : A dictionary of pygame events used to track user input

***

### reset
```python
def reset(self):
```

#### Purpose
used to clear entries and reset class members y_gap and selected index

#### Arguments
None | Accesses class memebers

***

### draw_combo_box
```python
def draw_combo_box(self, screen
```

#### Purpose
This function draws the combo box.

**Not intended for public use**

#### Arguments
screen : This variable is used to draw rects and blit surfaces.

***

### set_position
```python
def set_position(position_vector)
```

#### Purpose
This function sets the position of the combo box

#### Arguments
position_vector : This is a vector object that contains the desired position of the combo box
 
***

### get_value
```python
def get_value(self)
```
#### Purpose
This function returns the value inside the selected entry. 

#### Arguments
None | Accesses class members

***

### get_directory
```python
def get_directory(self)
```
#### Purpose
This returns the directory class member.

#### Arguments
None | Accesses class members

***

### add_entry
```python
def add_entry(self, input_text, directory='')
```
#### Purpose
This function adds a new entry to the combo box.

#### Arguments
input_text : This is the desired input to be displayed by the combo box. 

directory : This is an optional argument that is used to stored directory paths. Useful for creating a combo box full of files. Store the name of the file in input_text but the path in the directory text.

***

### truncate_image
```python
def truncate_image(self, entry)
```
#### Purpose
This function truncates the input_text surface if it exceeds the length of the combo box.

**Not intended for public use**

#### Arguments
entry : the entry to be truncated

***

### restore_image
```python
def restore_image(self, entry)
```

#### Purpose
This function is used to restore the image when the entry was scrolling and is no longer active. 

**Not intended for public use**

#### Arguments
entry: The entry to be restored

***

### scroll_text
```python
def scroll_text(self, entry)
```

#### Purpose
This function scrolls the text horizontally of the entry when the combo box is active and the mouse is hovering over it.

**Not intended for public use**

#### Arguments
entry : This is the entry to be scrolled. 

***

### scroll_entries

```python
def scroll_entries(self, events)
```
#### Purpose
This function scrolls the entries vertically when the combo box is active and a scroll event occurs.

**Not intended for public use.**

#### Arguments
events : This is the event dictionary containing the pygame.MOUSEWHEEL events 


