# Prerequisites
Save this image as _subtexture_example.png_

![subtexture_example](https://github.com/lindorffs/voidgen/assets/37172070/667e5e73-6263-4252-9611-ebf3438ca015)

_note: do no redistribute._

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

function update()

end

function render()
end
```

# Expected Results
