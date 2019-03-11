# Event Engine

## Structure of an event
```
{
    "id": "chapter_01_01",
    "category": "energy",
    "character": "eileen",
    "condition": [
        ["eileen:affection", 10, "greater"],
        ["turn_no", 1, "greater"],
        ["productivity", 10, "lesser"],
        ["ch_01:chapter", "chapter_01_00", "chose:any"]
    ],
    "description": {
        "en": ["Yada yada"]
    },
    "yes_action": {
        "productivity": 1,
        "energy": 1,
        "affection": 1
    },
    "no_action": {
        "productivity": 1,
        "energy": 1,
        "affection": 1
    },
    "yes_caption": "Yes",
    "no_caption": "No",
    "yes_description": {
        "en": ["eileen::Yes Choice Description"]
    },
    "no_description": {
        "en": ["No Choice Description"]
    },
    "play_on": 1
}
```

* `id`: A unique id identifying the event.
* `category`: Category of the event. Can be anything but should ideally be one of the pre defined catergoies in game.
* `character`: Character who will be delivering this event. This should be an unique id associated with the character.
* `condition`: It's a list containing lists in the form [name, value, preset]. Preset can be either “greater”, “lesser”, “equal”, “greater_equal”, “lesser_equal”. Only in case of affection, name should be of form, character_id:affection. If no condition are there, this can be set to `[]`.
* `description`: Description of the event to be shown to the user. Can take multiple entries in the form `"language_code": ["description line #1", "description line #2"]`
* `yes_action`: Variables to be changed when player selects the yes choice.
* `no_action`: Optional. Variables to be changed when player selects the no choice.
* `yes_description`: Dialogue to play when the player selects the yes choice.
* `no_description`: Dialogue to play when the player selects the no choice.
* `play_on`: Optional. When given a number greater than zero, the event will be played on the given turn.

## Structure of the folder

All events should be placed under folder `data/` and events should be segrerated chapter wise. So all events for chapter_01 will go under the folder `chapter_01/` and so on.
Every chapter folder should contain an `index.json` file which is used for tracking which files to load.

```
[
    ["event_01", 1]
]
```

The entries in the index file areof the form, `["file_name", version]`. The version will mostly be useful when we release the game and need to tweak an event. So instead of rechecking every event, we will just check if version code is changed and load only that event file.

## Notes

* Different character can be made to speak in an event by providing the character in the description in the form `"eileen::text to be spoken"`
* Player name can be added in the description by putting in `#NAME~.
* To check if an event has been seen, this condition format can be used. `["ch_id:chapter", "event_id", "chose:(yes|no)"]`
* To play event based on how much money has been earned this chapter, this condition format can be used. `["current:money", 2000, "greater"]`
* To play event based on how much money has been earned this chapter, this condition format can be used. `["last:money", 2000, "greater"]`