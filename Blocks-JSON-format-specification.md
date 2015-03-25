# Block
Each block is defined by `object`:

```json
{
	"name": "BlockName",
	"key": "blockKey",
	"width": 50,
	"height": 50,
	"passable": true,
	"css": "block-class",
	"data": {}
}
```

## Passable
Block can be passable for one or more or all characters. Valid possibilities are:
- `boolean` for passable / unpassable block:
```json
{
	"passable": true
}
```
- `object` for passability depending on color (default is `false`, but can be changed):
```json
{
	"passable": {
		"red": false,
		"blue": true,
		"default": true
	}
}
```
## CSS classes
Accepts `string` with **one** CSS class or `array` with more classes:
```json
{
	"css": "some-class"
}
```
```json
{
	"css": [
		"some-class",
		"other-class"
	]
}
```

## Data
Data can contain specific values for block logic. There is no specification for data yet, but at least empty object is required.