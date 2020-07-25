# Resource Manifest
File: Resource Pack > manifest.json

Definition file for the resource pack as a whole. 

# Example

```json
{
	"format_version": 2,
	"header": {
		"name": "Penguin",
		"description": "Penguin resource pack",
		"uuid": "0b84af57-7d06-4cf2-9d31-bfb51b381a28",
		"version": [ 1, 0, 0 ],
		"min_engine_version": [ 1, 13, 0 ]
	},
	"modules": [
		{
			"type": "resources",
			"uuid": "2c483d00-49ff-46ae-b795-5f4f4f0a42bd",
			"version": [ 1, 0, 0 ]
		}
	]
}
```

# Notes

## UUID
This must be a unique number for both the `header` and `modules` sections.
- [UUID Generator](https://www.uuidgenerator.net/)
- The `header` UUID is referenced in the [Behavior Manifest](behavior_manifest) file

## Modules > Type
Defines the type of module for the resource pack.

| Type | Description |
| --- | --- |
| resources | Resource pack (use in resource packs - commonly used) |
| data | Behavior pack (use in behavior packs - commonly used) |
| client_data | Client scripts (use in behavior packs) |
| interface | |
| world_template | |
| skin_pack | |