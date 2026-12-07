# godot-sdk

Godot 4 addon that lets Glitchscout's AI test agents observe and play your game: input injection, step mode,
navigation queries and screenshots. Compiled out of release builds.

## Install

Run `gscout init` in your Godot project. It puts this addon at `addons/glitchscout/`, turns the plugin and its
`Glitchscout` autoload on in `project.godot`, creates `qa/features/` and adds `.glitchscout/` to `.gitignore`. It
says what it changed and writes over nothing that's there.

By hand, it's the same thing: copy `addons/glitchscout/` into your project and enable **Glitchscout** under
Project → Project Settings → Plugins. That registers the `Glitchscout` autoload.

The addon does nothing unless Glitchscout launches the game with
`-- --glitchscout-endpoint=… --glitchscout-token=…`, and only in a debug build or one exported with the `qa`
feature tag.

Optional project settings:

| Setting | Default | Meaning |
|---|---|---|
| `glitchscout/movement_space` | `camera` | How movement input is interpreted: `camera`, `world` or `screen` |
| `glitchscout/physics/move_speed` | unset | Player move speed, units per second |
| `glitchscout/physics/jump_height` | unset | Player jump height, units |
| `glitchscout/physics/units_per_meter` | unset | World units per meter. Unset, Glitchscout assumes 32 for a 2D game (its player is a `Node2D`) and 1 for a 3D one. Glitchscout sees what's within 500 m of the player. The manifest reports that radius as of the handshake, before a game on its menu has a player |
| `glitchscout/camera_actions`, `glitchscout/combat_actions` | empty | Input actions that steer the camera or fight |
| `glitchscout/axes` | empty | Virtual 2D axes Glitchscout can drive with one analog input, `{name: [negative_x, positive_x, negative_y, positive_y]}` in `Input.get_vector` order, e.g. `{"move": ["move_left", "move_right", "move_forward", "move_back"]}` |
| `glitchscout/world_types` | empty | Your own world types, so Glitchscout knows what they are: `{type: {means, like, states, properties}}` (see [World types](#world-types)) |
| `glitchscout/step/method` | `hold` | How step mode makes the game wait between steps: `hold` blocks the main loop (nothing in the game runs or notices); `pause` pauses the scene tree instead, for games where blocking doesn't work |

## Starter sample

`samples/starter/` is a small game with the addon set up and two tests that pass, to try Glitchscout on before
your own project. `gscout init --sample <dir>` writes it, with the addon in place, wherever you like. See its
README.

## What Glitchscout sees

Put nodes in these groups. Each may define `glitchscout_observe() -> Dictionary` to add fields; an `"id"` key
overrides the node path as its identifier, and `"name"` gives it a [display name](#display-names). Glitchscout
computes distances from the player itself.

| Group | Is | Fields from `glitchscout_observe()` |
|---|---|---|
| `player` | the player (first node in the group) | `health`, `state_flags`; position, velocity (`CharacterBody`/`RigidBody`) and `is_grounded` are read automatically. A NaN or infinity anywhere in the observation is sent as 0 and adds the `non_finite` flag here |
| `glitchscout_interactable` | doors, levers, pickups, NPCs | `type`, `name`, `state`, `enabled`, `required_action`, `interaction_range`, `requires`, `affordance` |
| `glitchscout_collectible`, `glitchscout_pushable` | added to an interactable: a pickup to route through, an object to push | (sets `affordance` to `collect` or `push`) |
| `glitchscout_threat` | enemies | `type`, `name`, `health`, `attack_range`, `state` |
| `glitchscout_hazard` | spikes, lava, projectiles | `radius` (required), `type`, `damage`; velocity is read from a body or `velocity` |
| `glitchscout_observable` | anything else worth watching | `type`, `name`, plus any other fields (sent as `properties`) |

A node that isn't a `Node2D` or `Node3D` (a game manager, say) has no position, so no radius leaves it out.

### Display names

Give an interactable, threat or observable the name a player reads for it (an NPC's name, a shop's sign) and a
step can use that name instead of the id: `When the player talks to "Arun"`. Set it as `glitchscout_name`
metadata in the inspector (Add Metadata), or return it as `"name"` from `glitchscout_observe()`:

```gdscript
func glitchscout_observe() -> Dictionary:
    return {"id": "elder", "type": "npc", "name": "Arun"}
```

The metadata wins when a node has both. A thing with no display name, or a blank one, is sent without one: the
node's own name in the scene tree is never used, since a player doesn't see it. Names needn't be unique; a step
that names one shared by several things fails and lists a locator for each, so you can pick one.

An observable's `"name"` is its display name, not one of its `properties`. Hazards have no display name: name
them by id or type.

Nothing is marked by guessing: `gscout doctor` lists groups whose names look like pickups, crates or hazards,
and you decide whether to add them. With no node in the `player` group, it also names the nodes that look like
the player: 2D and 3D nodes with "player" in their name or script path, and `CharacterBody2D` and
`CharacterBody3D` nodes.

After an interaction (a press of an action an interactable requires, `interact` or `ui_accept`), interactables
and observables whose `state`, `enabled` or `collision` then changes are reported at any distance for
`glitchscout/interaction_delta_ticks` ticks (default 120), so a gate that a lever opens across the level is seen.

The current camera is reported too: position, yaw and pitch, and `mode` from `glitchscout/camera_mode` (default
`third_person`) or the camera's own `glitchscout_observe()`.

## Named places

A scenario can start the player somewhere by name, `Given the player is at "vault_door"`, with no coordinates
to read out of the editor, and send the player there the same way, `When the player goes to "vault_door"`. The
name is an entity's id or a marker's.

- **An entity.** The player is put in reach of it (its `interaction_range`, else 2 metres) and not on top of it,
  on the side the player is already on when that works. The spot is on the ground, on the navigation mesh or
  grid if there is one, where the player's collision shapes have room and nothing stands between the two. A
  hazard's `radius` is kept out of.
- **A marker.** For a place with nothing in it to name, add a `Marker3D` or `Marker2D` to the group
  `glitchscout_marker`. Its name is the node's name, or its `glitchscout_id` metadata. In 3D the player is put
  on the ground under the marker, so it can sit on the floor or at any height above it; in 2D, or with no ground
  there, the player is put exactly at it.

A marker named after an entity says where to stand for that entity, for when the spot Glitchscout picks isn't the
one you want. The addon lists the scene's markers and where they are when Glitchscout asks (`QUERY` kind
`named_places`), which is how a go-to step walks to one and how `gscout names` learns them. You can also list them
under `vocabulary: markers:` in `qa/game.yaml`, and `gscout lint` checks the names scenarios use.

## World types

A thing's `type` can be anything, but a few types have a meaning Glitchscout acts on in every engine. Report the
standard type where one fits, rather than your own name for it:

| Type | What it is | Group | Report |
|---|---|---|---|
| `exit` | leaves the scene for another when the player reaches it | `glitchscout_observable` | `to`: the scene it leads to (required) |
| `door` | lets the player through once open | `glitchscout_interactable` | `state`: `open`, `closed` or `locked` |
| `pickup` | an item the player collects, usually by touching it | `glitchscout_interactable` and `glitchscout_collectible` | |
| `npc` | a character the player talks to | `glitchscout_interactable` | |
| `container` | opened to take what is inside, such as a chest or a crate | `glitchscout_interactable` | `state`: `open`, `closed` or `locked` |
| `switch` | turned on or off to change something else, such as a lever | `glitchscout_interactable` | `state`: `on` or `off` |
| `checkpoint` | saves progress or moves the respawn point when reached | `glitchscout_observable` | |

A go-to step opens a closed door or container it is sent to, and ends once it collects a pickup it is sent to.
`gscout doctor` lists the types your game reports and says which ones Glitchscout doesn't know.

### Exits

An exit is where the player leaves one scene for another: a door to the next level, the edge of the map, a portal.
Tag it so tests can say "leave for the stealth tutorial" without coordinates. Put the node in the
`glitchscout_observable` group and give it the standard type `exit`, with the scene it leads to as `to` (sent as
`properties.to`): the name `load_scene` takes for that scene.

```gdscript
func _ready() -> void:
    add_to_group("glitchscout_observable")

func glitchscout_observe() -> Dictionary:
    return {"id": "village_exit_east", "type": "exit", "to": "tutorial_stealth"}
```

`When the player goes to "village_exit_east"` then counts as arrived once the game changes to `tutorial_stealth`,
and a test can find the exit by where it leads, `"type=exit prop.to='tutorial_stealth'"`.

### Your own types

For a type of your own, say what it is in the `glitchscout/world_types` project setting, and which standard type it
behaves like if one does. Glitchscout then treats it as that type, while tests still name it by your type
(`type=portal`):

```gdscript
# In an editor script or plugin, or by editing project.godot.
ProjectSettings.set_setting("glitchscout/world_types", {
    "portal": {"means": "teleports the player to another level", "like": "exit", "states": ["charging", "active"]},
    "shrine": {"means": "a save point that also heals", "like": "checkpoint"},
})
```

`means` is required; `like`, `states` and `properties` are optional. The addon sends these in the handshake and
leaves out, with a warning, an entry with no `means` or a `like` that isn't a standard type. A project can also
declare them under `world_types:` in `qa/game.yaml`, which wins where both name a type.

## Debug commands

Glitchscout sets up tests with debug commands, and runs only the ones you register (plus six built-ins):

```gdscript
var gs := get_node_or_null("/root/Glitchscout")  # null in a build without the addon
if gs:
    gs.register_command("give_item", _give_item, "Adds items to the inventory", {"item": "string", "count": "int"})

func _give_item(args: Dictionary) -> Variant:
    if not args.has("item"):
        return "give_item needs an item"  # a String refuses the command with that message
    inventory.add(args.item, args.get("count", 1))
    return null                           # null or true: done; a Dictionary: done, sent back as the result
```

The recommended standard set is `set_flag {name, value}`, `god_mode {enabled}`, `save_game {slot | path}`,
`load_save {slot | path}`, `give_item {item, count}` and `set_time {time}`. Built in, and replaced by a registration of the same name:
`teleport {position}` or `{to}` (see [Named places](#named-places)), `load_scene {scene}`, `set_seed {seed}`, `time_scale {scale}`, `scene_groups` (read-only:
the node groups in the scene with their sizes) and `player_candidates` (read-only: the nodes that look like the
player, each with its node path, class and script). Unregister commands when
the node that handles them leaves the tree. `gscout fixture capture <name>` calls `save_game` with a `path` (a file
under the game repository's `qa/fixtures/saves/`) and keeps the fixture only if `load_save` with that path brings
the same state back in a fresh launch.

With both `save_game` and `load_save` registered, Glitchscout checks saving on its own: it saves, reloads the
scene, loads and compares what it observes before and after, and reports anything the save lost. Expose the
state a save must keep (flags, inventory) on an observable node so the check can see it:

```gdscript
func _ready():
    add_to_group("glitchscout_observable")

func glitchscout_observe() -> Dictionary:
    return {"id": "game_state", "flags": flags, "inventory": inventory}
```

## Navigation

Glitchscout plans routes with your `NavigationRegion3D`/`2D` navmesh. Mark how each `NavigationLink3D`/`2D`
is crossed with the `glitchscout_link_type` metadata: `walk`, `jump`, `drop`, `ladder` or `teleport`. Without it,
a link that falls more than one unit counts as `drop`, and any other as `jump`.

**No navmesh?** A grid-based game can call `Glitchscout.use_nav_grid(grid)` with an `AStarGrid2D` whose points are
world positions (`cell * cell_size + offset`). Glitchscout then plans walking paths through cell centres. With
neither, navigation queries fail with `no_navmesh` and the manifest reports `navmesh: false`, so Glitchscout
explores without a map.

Raycasts take physics layer names (Project Settings → Layer Names). A hit reports the `glitchscout_id`
(metadata) of the collider or of its nearest observable ancestor.

## UI

Glitchscout sees buttons, check boxes, option buttons, line edits, sliders, spin boxes and labels, plus any
Control in group `glitchscout_ui`. Give elements stable ids with the `glitchscout_id` metadata (otherwise the
node path is used). It presses buttons the way a player does, by focusing them and pressing `ui_accept`. Only
when a control can't take focus, and for line edits, which react to real keys only, does it activate the control
directly; reports flag those activations. UI inside a `SubViewport` is listed, but its rects are in the
sub-viewport's own pixels, not the screen's.

A button reports its caption as its text, also when the caption is a `Label` or `RichTextLabel` inside it (a
`TextureButton`, or a `Button` with no text of its own); that caption isn't listed separately.

Sliders, text fields and option buttons have no fixed text of their own: what's typed or selected changes as a
test runs. They're named by a **label** instead, the first of:

1. the `glitchscout_label` metadata on the control;
2. its `accessibility_name` (Godot 4.5 and later);
3. a text field's `placeholder_text`;
4. the `Label` or `RichTextLabel` just before it in the same parent (the usual "Volume [slider]" row), unless
   another control comes between them.

Buttons and check boxes get a label only from the first two; their text names them. An option button's open
list (a `PopupMenu`) isn't listed: tests pick an option by its text or index instead.

## Input

Glitchscout plays through your InputMap: every action is available, and so is every virtual axis in
`glitchscout/axes`. Its input arrives as `InputEventAction`s, so both `Input.is_action_pressed()` and `_input()`
handlers see it, exactly from the frame it applies to. It never sends raw key or mouse events.

## Step mode

Glitchscout normally runs the game in **step mode**: it is held from the handshake on, and each STEP from
Glitchscout runs exactly N physics and N idle frames. Launch with `--fixed-fps 60` and
`--audio-driver Dummy` (Glitchscout does this for you). `-- --glitchscout-time=realtime` lets the game run
freely instead, and `-- --glitchscout-step-method=pause` overrides the project setting. Code that reads the
wall clock (`Time.get_ticks_msec()`) sees jumps while the game is held; use `delta` or physics frames.

## Screenshots

Glitchscout's CAPTURE grabs what the viewport last rendered, so it needs a renderer (it is refused in a
`--headless` run). Routine screenshots are kept to 256 KB (JPEG at lower quality, then smaller, as needed);
visual baselines are lossless PNG at full resolution, up to the protocol's 4 MB frame cap. The SDK asks for
a 4 MiB WebSocket send buffer; frames bigger than the buffer it gets go out in chunks, without blocking the
game.

Glitchscout can also ask for a stream of frames, one every N ticks, to build a video of a failed test in game
time. Frames are captured while the game is held, so they add wall time (a few milliseconds a frame) but never
change game timing. A frame that can't be sent is skipped. Streaming needs a renderer too, so a `--headless`
run has no video.

## Events and logs

`gs.event("dialogue_started", {"npc_id": "elder"})`, with `gs` looked up as under Reset, reports a game
event; events sent before the session opens are kept and delivered in order. List the event names your game
sends in the `glitchscout/events` project setting so Glitchscout knows to expect them. Scene changes are
reported as `scene_changed` automatically.

When the game itself holds the player, say so with `gs.set_state_flag("in_dialogue")` as the hold starts and
`gs.set_state_flag("in_dialogue", false)` as it ends. The standard holds are `in_dialogue`, `cutscene`, `loading`
and `paused`. Observations carry them in `state_flags` whether or not the scene has a player, so an intro dialogue
over the main menu is seen as one: Glitchscout advances a dialogue, and waits out the other holds, before it acts.

Errors, warnings and printed lines are forwarded as they happen (GDScript and shader errors with their file,
line and function), up to 200 a frame; a flood beyond that is reported as one "log lines dropped" line.

## Reset

Between test runs Glitchscout reloads the current scene. If your game keeps state outside the scene (autoloads,
statics), register a reset that clears it and starts the level afresh:

```gdscript
var gs := get_node_or_null("/root/Glitchscout")
if gs: gs.set_reset_handler(_reset)
```

## Shipping builds

The SDK must not ship. In every release export preset, add `addons/glitchscout/*` to **Resources → Filters to
exclude files**; the addon's export plugin then also drops its autoload and plugin entry from the exported
project settings, and reports an error if a release preset would still include SDK files. A QA build that
should keep the SDK is a release preset with the `qa` custom feature tag and no exclusion. See
`export_presets.cfg` for both. `tools/releasescan` checks an exported pack (`go run . path/to/game.pck`
fails if the SDK is in it); CI runs it on a Release and a QA export.

Code that talks to the SDK should look it up with `get_node_or_null("/root/Glitchscout")`, as above, so it still
runs when the SDK isn't there.

## Development

Godot 4.7.2 (see `.godot-version`) and Go are needed. Run `scripts/test.sh`. Suites that need a real
renderer live in `render_tests/`: `RENDER=1 scripts/test.sh -a res://render_tests` (CI runs them under Xvfb).
