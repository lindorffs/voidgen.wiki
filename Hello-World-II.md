# Prerequisites
Save the following image as _galaxy.png_ in the same directory as voidGEN.exe

![galaxy](https://github.com/lindorffs/voidgen/assets/37172070/d6d151ca-8fa8-443d-bfe8-39a025ca4c31)

**OR**

use another image and change _galaxy.png_ in the code.


# Loading Resources

To load images as textures, use
```lua
load_texture(texture_id, file_path)
```
The source image must be a .png formatted image.

To render textures, use
```lua
render_texture(texture_id, x, y, w, h, centered, rotation)
```
The w and h parameters are used to define the size of the textures draw area. The rotation parameter is a number, in degrees, which rotates the textures draw area.

#  `pre_init.lua`
```lua
-- disable screen resizing and get the screen size
disable_screen_resize()
screen_width, screen_height = get_screen_dimensions()

-- load ./galaxy.png as a texture with the ID galaxy.
load_texture("galaxy", "./galaxy.png")

-- used in the render_texture call
local rotation = 0
function update()
	-- rotate 0.1 degrees per tick (30 ticks per second * 0.1 degrees per tick == 3 degrees per second)
    rotation = rotation + 0.1
end

function render()
    -- Render the texture "galaxy" at the center of the screen, with a draw width of 1/2 the screen_width and a height of 1/2 the screen_height.
    render_texture("galaxy", screen_width/2, screen_height/2, screen_width/2,screen_height/2,true,rotation)
end
```

# Expected Results
![image](https://github.com/lindorffs/voidgen/assets/37172070/01619cb6-895c-4810-955b-34d188b5f289)
