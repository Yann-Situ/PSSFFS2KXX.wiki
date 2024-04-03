# System

The states of the state machine are nodes that can be coded to obtain the wanted behavior.
Their functions (`enter`, `exit`, `process` and `physics_process`) are called by the state machine node.

The connexions between states are controlled within the state code, depending on statuslogic variables and are supervised by the state machine in the `_process` and `physics_process` functions using a call to the `change_state` method.

Statuslogic should manage the exterior dependencies and all the logic variables. It should also depend on a input controller to handle different behaviors.

# Nodes

- `State` (Node):
   
    Handles the state of a character: run the appropriate animations, the
        related functions and exit the state depending on the associated Status
        Resources.
    Four functions are called by the supervisor `StateMachine` node:
    - `enter(previous_state : State = null) -> State`: called when entering this `State`.
           If there is an immediate transition, return the next `State`, otherwise return `self` or `null`.
    - `exit() -> void`: called just before entering the next `State`. Should not contain await or time stopping functions
    - `process(delta) -> State`: called by the parent `StateMachine` during the `_process` call, after the `StatusLogic` `process` call.
    - `physics_process(delta) -> State`: called by the parent `StateMachine` during the `_physics_process` call, after the `StatusLogic` `physics_process` call.

- `StateMachine` (Node):

    The `StateMachine` node links the `StatusLogic` to the `State` nodes:
        it calls the `StatusLogic` process functions and handles the connexions between
        different `State` nodes and contains a `current_state` variable to call
        the appropriate process functions.

- `StatusLogic` (Node):

    `StatusLogic` handles and updates multiple boolean and `Status` resources and perform the logic
        between them depending on the inputs from an `InputController` node.
        `StatusLogic` often manages `Status` and `Trigger` Resources.

- `InputController` (Node):

    Manages the inputs. For a NPC, this can be done with code logic or
        behaviour tree. For a playable character, use the `Input.event` to handle it.

# Helpful Resources

- `Status` (Resource):

    Handles two bools related to a feature. For exemple a `Status` "jump" will
        contain the bool `jump.is` to know if a Character is jumping and a bool
        `jump.can` to know if it can jump.

- `Trigger` (Resource):

    Handles bools related to a button: `trigger.pressed`, `trigger.just_pressed`
        and `trigger.just_release`.