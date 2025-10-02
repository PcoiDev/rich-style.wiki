## Basic Styling

```py
from rich_style import bold, italic, underline, strikethrough

print(bold("Bold text"))
print(italic("Italic text"))
print(underline("Underlined text"))
print(strikethrough("Strikethrough text"))
```

## Bullet Lists

```py
from rich_style import bullet_list, bold

tasks = [
    "Complete report",
    "Send email to client",
    "Buy groceries"
]

print(bold("Task List:"))
print(bullet_list(*tasks))
```

## Background and Foregrounds

```py
from rich_style import presets, foreground, background, layers

print(foreground(presets.red, "Red text"))
print(background(presets.blue, "Text with blue background"))
print(presets.green("You can also do something like this!", layers.BACKGROUND))
```

```py
from rich_style import presets, foreground, background

print(foreground(presets.red, "Red text"))
print(background(presets.blue, "Text with blue background"))
```

## Rainbow Text & Random Color

```py
from rich_style import rainbow_text, random_color
print(rainbow_text("This is a rainbow text message."))

chosen_color = random_color()
print(chosen_color("Yes, it's randomized"))
```

## Utility Prints

```py
from rich_style import info, success, warn, error, timed_print

info("This is an informational message.")
success("This is a success message.")
warn("This is a warning message.")
error("This is an error message.")
timed_print("This is a timed print message.")
```

## Mutable Print
```py
from rich_style import mutable_print
from time import sleep

mutable = mutable_print("Loading")
sleep(1)
mutable("Still loading...")
sleep(1)
mutable("Done!\n")
```

> [!WARNING]  
> You can only use a mutable print when it's the last print.

## Gradients

## Color Maps

