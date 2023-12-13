
# The Form class

The form class can be considered the FuzzyForms Brain. It handles all inputs and drawings of the form itself, buttons, label, entry fields, and combo boxes. It was designed to be fairly easy to use and implement.

***

 Implementing The Class

***

 import pygame
from form import Form

pygame.init()
clock = pygame.time.Clock()
running = True
screen_width = 800
screen_height = 600

new_form = Form(100,100,400,400)


  > update(self, screen, events)