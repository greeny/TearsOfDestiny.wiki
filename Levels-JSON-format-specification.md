# Level
Each level data must return object with following properties:

```json
{
	"name": "Level name",
	"description": "Level description",
	"width": 800,
	"height": 600,
	"map": [],
	"characters": {}
}
```

## Map
The `level.map` array can contain only objects with this properties:

```json
{
	"type": "object type",
	"x": 50,
	"y": 50
}
```

Depending on type, it can have more properties:

### Type = block
This adds single block defined in blocks.json file. 

```json
{
	"value": "blockKey"
}
```

### Type = custom
This adds single block defined for level, optionaly extending some block from blocks.json. Block data are the same as in blocks.json file

```json
{
	"value": {},
	"extend": "blockKey"
}
```
### Type = text
This adds text to map, optionally setting font size.

```json
{
	"value": "Text",
	"size": 15
}
```

## Characters
The `level.characters` object looks like this:

```json
{
	"red": {
		"x": 50,
		"y": 50
	},
	"blue": {
		"x": 50,
		"y": 50
	}
}
```

# Other
Code does not have to be indented like this. It is used just for better readability.