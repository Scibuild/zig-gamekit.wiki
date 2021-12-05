Welcome to the zig-gamekit wiki!

This isn't my game framework, but seeing that it hadn't been updated in 10 months, no longer compatible with zig-master I (@Scibuild) decided to update and document this framework as I use it for my own game. The code is generally easy to read (one of zig's strongest features) so for now this wiki will mostly be a place to document different tips, tricks and patters I or others come cross, starting with the one that inspired this wiki:

## Camera transform

Multiple render passes can be used to separate graphics drawn transformed by a camera matrix and UI graphics, or even just to separate graphics draw at the center, right or left of the screen. Just remember to set the correct clear action on subsequent layers.

```zig
    gfx.beginPass(.{ .trans_mat = camera_transform, .color = Color.black });
    gfx.draw.fontbook.setColor(Color.white);
    gfx.draw.text("World space layer", 0, 0, null);
    gfx.endPass();

    gfx.beginPass(.{ .color_action = .load });
    gfx.draw.fontbook.setColor(Color.purple);
    gfx.draw.text("UI layer", 5, 40, null);
    gfx.endPass();
```