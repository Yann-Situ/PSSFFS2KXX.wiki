## Affiliation Systems

### Ball holding system
Pickup call order:
- `holder.pickup_ball(ball)`
    - `ball.pickup(holder)`
		- `old_holder.free_ball(ball)` if the old_holder was not the current room
		- reparenting system
		- `ball.disable_physics()`
		- `ball.on_pickup(holder)` additional effect
Throw call order:
- `old_holder.throw_ball(...)` or any function that calls ball.throw(...)
    - `ball.throw(position, velocity)`
		- `ball.enable_physics()`
		- `old_holder.free_ball(ball)`
		- reparenting system
		- `ball.on_throw(old_holder)` additional effect

### Ball selection system
call orders:
- `ball.select(selector)`
    - `selector.select_ball(ball)` optional, only if the method exists
- `ball.deselect(selector)`
    - `selector.deselect_ball(ball)` optional, only if the method exists

### Character holding system
Should be rework. Scripts depending on this system: rails, zipline, basket, player, character.
current call orders:
- `character.get_in(holder)`
    - `old_holder.free_character(character)`
    - `character.disable_physics()`
- `character.get_out(...)`
    - `character.enable_physics()`
    - `old_holder.free_character(character)`

Possible new implementation using state system:
CharacterHolder is a Node2D, that has an `@export var held_state : HeldState` that is supposed to implement the behavior of the character when it is held.
CharacterHolder should check for a condition to hold a character. If this condition is met, it should call character.can_be_held(new_holder) (which handles priorities between handlers) and in case it is true, call character.get_in(new_holder).
I don't know yet how to handle get_out and free_character... Maybe just using states, with exit and conditions inside the node code?
I don't know how to handle multiple characters... Maybe states are not suited? Maybe just implement process(delta, character) functions?
Maybe decorrelate PlayerHolder from CharacterHolder?