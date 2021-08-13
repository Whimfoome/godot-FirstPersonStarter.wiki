Welcome to the godot-FirstPersonStarter wiki!

# Here are some Frequently Asked Questions!

***

**Q: Why does my mouse always gets captured when clicking inside the game window?**  
A: Check the `func _input(event: InputEvent)` inside Player.gd and **delete**
```gdscript
if event is InputEventMouseButton:
		if event.button_index == BUTTON_LEFT && event.pressed:
			Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)
```
This was done, because in the Web/HTML5, the mouse has to be captured in some way via mouse click.
***