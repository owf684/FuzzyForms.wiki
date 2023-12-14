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
