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
