# AI
## Observations
AI has existed in video games for a long time. Perhaps the most simple and widely known example of video game AI is the Goomba from Mario Bros. The Goomba walks forward 

## Generalizations

## The FSA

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
Configure an AI in your browser [right now](https://github.dev/Jacob-C-Smith/G10-Schema/blob/main/examples/ai/goomba%20ai.json)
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

