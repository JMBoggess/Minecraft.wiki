# Behavior Manifest
File: Behavior Pack > manifest.json

Definition file for the behavior pack as a whole. Behavior packs define how objects act within gameplay.

# Example

```json
{
	"format_version": 2,
	"header": {
		"name": "Penguin",
		"description": "Penguin behavior pack",
		"uuid": "3c4970c1-d9bd-44c4-84e7-2ba21315db73",
		"version": [ 1, 0, 0 ],
		"min_engine_version": [ 1, 13, 0 ]
	},
	"modules": [
		{
			"type": "data",
			"uuid": "0dc650a0-6c85-4a7d-9d9a-f13cabfab3a5",
			"version": [ 1, 0, 0 ]
		}
	],
	"dependencies": [
		{
			"version": [ 1, 0, 0 ],
			"uuid": "0b84af57-7d06-4cf2-9d31-bfb51b381a28"
		}
	]
}
```

# Notes

## UUID
This must be a unique number for both the `header` and `modules` sections.
- [UUID Generator](https://www.uuidgenerator.net/)

**Dependencies section**<br />
- Use the same UUID as found in the `header` section of the [Resource Pack Manifest](resource_manifest) file

## Modules - Type
Defines what type of module is being added.

| Type | Description |
| --- | --- |
| resources | Resource pack (use in resource packs - commonly used) |
| data | Behavior pack (use in behavior packs - commonly used) |
| client_data | Client scripts (use in behavior packs) |
| interface | |
| world_template | |
| skin_pack | |

