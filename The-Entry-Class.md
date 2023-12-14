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
