### Races
```
Races: [
	{
		_id: <race>_<subRace>,
		statModifiers: [
			{
				stat: string,
				modifier: number,
			}
		],
		proficiencies: [
			{
				type: "skill" | "weapon" | "armor" | "language" | "tool",
				name: string,
			}
		],
		specialAttributes: [
			{
				name: string,
				description: string,
			}
		]
	}
]
```

### Classes
```Classes
Classes: [
	{
		_id: <class>_<subClass>,
		hpDie: number,
		possibleProficiencies: [
			{
				type: "skill",
				name: string,
			}
		],
		mandatoryProficiencies: [
			{
				type: "skill" | "weapon" | "armor" | "language" | "tool",
				name: string,
			}
		],
		spellcasting: {
			<level>: {
				spellsKnown: {
					<spellLevel>: number,
				},
				spellSlots: {
					<spellLevel>: number,
				}
			}
		},
		counter: {
			name: string,
			perLevel: {
				<level>: number,
			}
		},
		specialAbilities: [
			{
				name: string,
				description: string,
			}
		],
		gold: number,
		possibleEquipment: [ <name> ],
	}
]
```

### Equipment
```Equipment
Equipment: [
	{
		_id: <name>,
		type: "weapon" | "armor" | "spellcasting" | "other" | "pack",
		description: string | [ <pack_item_name> ],
	}
]
```

### Backgrounds
```Backgrounds
Backgrounds: [
	{
		_id: string,
		proficiencies: [
			{
				type: "skill" | "weapon" | "armor" | "language" | "tool",
				name: string,
			}
		],
		equipment: [ <name> ],
		specialAbilities: [
			{
				name: string,
				description: string,
			}
		]
	}
]
```