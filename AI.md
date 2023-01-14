# Observations
The Goomba from the Mario franchise is an example of a video game AI. The Goomba can do two things. The Goomba can **walk to the left**, and the Goomba can **attack** the player. These actions can be thought of as states. The "run left" state will move the Goomba to the left. The "attack" state will damage the player, after which the Goomba will return to the "run left" state. For a more complicated example, one may observe the Grunt from the Halo franchise. The Grunt has many states. The Grunt can be idle, alert, sleeping, suicide bombing, attacking the player, or hiding. A Grunt may be in the "attack" state. If you kill the Elite who is leading the grunt, he will get scared, and enter the "hiding" state. A grunt may be in the "idle" state. If the grunt sees you, it may enter the "attack" state, and so on. It would appear that one can describe any automaton by describing its states, and under which circumstances they will change. This abstraction is as simple as it is powerful.

# Making JSON from observations
Using the AI Schema, one can define each state of the AI, and what state the AI will start in. In the case of a Goomba, one might produce something like this.

Goomba AI.json :
```json
{
    "$schema"       : "https://raw.githubusercontent.com/Jacob-C-Smith/G10-Schema/main/ai-schema.json",
    "name"          : "Goomba AI",
    "states"        : [
        "RUN LEFT",
        "ATTACK"
    ],
    "initial state" : "RUN LEFT"
}
```

If you would like to, reader, you may configure an AI in your browser [right now](https://github.dev/Jacob-C-Smith/G10-Schema/blob/main/examples/ai/goomba%20ai.json). Consider how you want your AI to act, and how you might translate these behaviors into states. Make certain to validate your AI against the [AI Schema](https://raw.githubusercontent.com/Jacob-C-Smith/G10-Schema/main/ai-schema.json). If you are using Visual Studio Code, any validation errors in your JSON can be found as warnings in the "Problems" panel of the IDE.  

When you have configured an AI to your liking, you may add to the entity, the AI object, or a path to a file containing the AI JSON on the filesystem. 

Goomba.json :
```json
{
    "$schema"       : "https://raw.githubusercontent.com/Jacob-C-Smith/G10-Schema/main/entity-schema.json",
    "name"          : "Goomba",
    "parts"         : [
        ...
    ],
    ...
    "ai" : "Goomba AI.json"
}
```

```c
// Initialized data
GXEntity_t *p_goomba = get_entity(p_instance->context.scene, "Goomba");
GXAI_t     *p_ai     = p_goomba->ai;

...

// Pre AI update
set_ai_pre_update_callback(ai, &goomba_preupdate);

// AI update
add_ai_state_callback(ai, "ATTACK", &goomba_state_attack);
add_ai_state_callback(ai, "RUN LEFT", &goomba_state_run_left);

```

```c
void goomba_preupdate ( GXEntity_t *goomba )
{

    // Initialized data
    GXInstance_t *instance = g_get_active_instance();
    GXEntity_t   *mario    = get_entity(instance->active_scene, "Mario");
    GXAI_t       *ai       = goomba->ai;

    // Are the goomba and Mario colliding?
    if(dict_get(entity->rigidbody->collisions, "Mario"))
    {
        // Attack mode
        ai->current_state = "ATTACK";
    }
    return;
}
```

```c
void goomba_state_attack ( GXEntity_t *goomba )
{
    // Attack Mario
    hurt_mario();

    // Stop attacking
    goomba->ai->current_state = "RUN LEFT";
}

void goomba_state_run_left ( GXEntity_t *goomba )
{
    // The goomba's location in memory
    vec3 *goomba_location = &goomba->transform->location;

    // Move the goomba left
    goomba_location->x -= 1;
}

```