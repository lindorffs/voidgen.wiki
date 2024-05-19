# Prerequisites
Save this image as _subtexture_example.png_

![subtexture_example](https://github.com/lindorffs/voidgen/assets/37172070/667e5e73-6263-4252-9611-ebf3438ca015)

_note: do no redistribute._

# Loading Resources
Resources such as fonts and images are preloaded and accessed using an ID.

To create subtextures, you must first load the source image as a texture. Then, use
```lua
create_subtexture(subtexture_id, source_texture, source_x, source_y, source_w, source_h)
```

To render subtextures, use
```lua
render_subtexture(subtexture_id, x, y, w, h, centered, rotation)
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
