# Prerequisites
If you are not on a Windows based system, change the file path for the font to a .ttf font.

# Loading Resources
Resources such as fonts and images are preloaded and accessed using an ID.

To load fonts, use
```lua
load_font(font_id, font_file_path, font_size_in_pixels)
```

To render text using a font, use
```lua
render_text(font_id, text_string, x, y, r, g, b, centered)
```
where _centered_ determines if the text should be centered around x,y or if it should be drawn with it's top left corner at x,y.

#  `pre_init.lua`
```lua
-- disable screen resizing and get the screen size
disable_screen_resize()
screen_width, screen_height = get_screen_dimensions()

-- load C:/Windows/Fonts/segoeui.ttf as a 32pixel font named "ui_font."
load_font("ui_font", "C:/Windows/Fonts/segoeui.ttf", 32)

function update()

end

function render()
    -- render the string 'Hello World!' using the 'ui_font' font in white at the center of the screen.
    render_text("ui_font", "Hello World!", screen_width/2, screen_height/2, 255,255,255,true)
end
```

# Expected Results
![image](https://github.com/lindorffs/voidgen/assets/37172070/b7e0cf28-7107-4399-886d-4adb3add3d86)
