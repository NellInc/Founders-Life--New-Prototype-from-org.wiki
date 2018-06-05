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
        ["productivity", 10, "less"]
    ],
    "description": {
        "en": "Yada yada"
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
    }
}
```

* `id`: A unique id identifying the event.
* `category`: Category of the event. Can be anything but should ideally be one of the pre defined catergoies in game.
* `character`: Character who will be delivering this event. This should be an unique id associated with the character.
* `condition`: It's a list containing lists.