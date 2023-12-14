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
