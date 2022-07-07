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
- ball.deselect(selector)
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