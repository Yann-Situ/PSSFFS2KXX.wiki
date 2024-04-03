## GDscript Groups

/!\ this is a bit outdated as groups are not really used in the current implementation.
A preferred paradigm is to use "components" and `@export var node : Node` to handle dependencies.

### physicbodies
Must inherit from `physicbodies.gd`.

### activables
Must inherit from `activable.gd`.

### breakables
Must have an `apply_explosion(momentum : Vector2)` function that handles explosion. It should returns whether the body has explode (if the collision box has been modified to null or layers to 0).
It's either an **area** or a **body** whose parent is the interesting node.
 For a base you can use `Breakable.gd`.

### electrics
Must have an `apply_shock(momentum : Vector2)` function that handles electric shockwave.
It's either an **area** or a **body** but its parent must be the interesting node, which is often in group **activables**
 For a base you can use `Electric.gd`.

### damageables
Must have a `apply_damage(damage : float, duration : float = 0.0)`.
It's either an **area** or a **body** but its parent must be the interesting node. For a base you can use `Damageable.gd`.

### balls
Must inherit from `ball.gd`.

### holders
Must have a `free_ball(ball : node)` method.
They can act and hold balls (example: player or pipeball).

### characters
Must have a `get_in(new_holder : Node)` and a `get_out(global_pos : Vector2, velo : Vector2)` function.

### characterholders
Must have a `free_character(character : node)` method.
