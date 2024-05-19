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

#  `pre_init.lua`
```lua
-- disable screen resizing and get the screen size
disable_screen_resize()
screen_width, screen_height = get_screen_dimensions()

-- load the source image, a 128x32 png file, containing 4 32x32 frames.
load_texture("source_image", "./subtexture_example.png")

-- create 4 subtextures for the 4 frames
create_subtexture("frame_1", "source_image", 0, 0, 32, 32)
create_subtexture("frame_2", "source_image", 32, 0, 32, 32)
create_subtexture("frame_3", "source_image", 64, 0, 32, 32)
create_subtexture("frame_4", "source_image", 96, 0, 32, 32)


function update()

end

function render()
	-- render the frames out of order.
    render_subtexture("frame_4", screen_width/2-48, screen_height/2-16, 32, 32, true, 0)
    render_subtexture("frame_2", screen_width/2-16, screen_height/2-16, 32, 32, true, 0)
    render_subtexture("frame_1", screen_width/2+16, screen_height/2-16, 32, 32, true, 0)
    render_subtexture("frame_3", screen_width/2+48, screen_height/2-16, 32, 32, true, 0)
	
	-- render the frames in order.
    render_subtexture("frame_1", screen_width/2-48, screen_height/2+16, 32, 32, true, 0)
    render_subtexture("frame_2", screen_width/2-16, screen_height/2+16, 32, 32, true, 0)
    render_subtexture("frame_3", screen_width/2+16, screen_height/2+16, 32, 32, true, 0)
    render_subtexture("frame_4", screen_width/2+48, screen_height/2+16, 32, 32, true, 0)
end
```

# Expected Results
![image](https://github.com/lindorffs/voidgen/assets/37172070/44728db9-2896-4a64-9e0d-ed79f076818f)

