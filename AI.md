# Observations
The Goomba from the Mario franchise is an example of a video game AI. The Goomba can do two things. The Goomba can **walk to the left**, and the Goomba can **attack** the player. These actions can be thought of as states. The "run left" state will move the Goomba to the left. The "attack" state will damage the player, after which the Goomba will return to the "run left" state. A more complicated example is the Grunt from the Halo games. The Grunt has many more states. The Grunt can be idle, alert, sleeping, suicide bombing, attacking the player, or hiding. 

# Generalizing observations into JSON
It appears that one can describe an automaton by describing its states, and how they will change. Using the AI Schema, one can describe each state of the AI. In the case of a Goomba, one might produce something like this:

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

If you would like to, reader, you may configure an AI in your browser [right now](https://github.dev/Jacob-C-Smith/G10-Schema/blob/main/examples/ai/goomba%20ai.json). 

When you have configured an AI to your liking, you may add the AI object to the entity, or a path to the AI on the filesystem; For example,
```json
{
    "$schema"       : "https://raw.githubusercontent.com/Jacob-C-Smith/G10-Schema/main/entity-schema.json",
    "name"          : "Goomba",
    "parts"         : [
        ...
    ],
    ...
    ,
    "ai" : {
        "$schema"       : "https://raw.githubusercontent.com/Jacob-C-Smith/G10-Schema/main/ai-schema.json",
        "name"          : "Goomba AI",
        "states"        : [
            "RUN LEFT",
            "ATTACK"
        ],
        "initial state" : "RUN LEFT"
    }
}
```

```c
// Initialized data
GXEntity_t *entity = get_entity(instance->active_scene, "entity");
GXAI_t     *ai     = entity->ai;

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

