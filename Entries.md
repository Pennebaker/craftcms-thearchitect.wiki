```
{
    "fields": [{
        "group": "Default",
        "name": "Entries",
        "handle": "entries", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Entries",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
            "sources": ["section:1","singles"], // Needs to be specified after generated. Unless you know the entry ID number. To select Singles use the string "singles".
            "limit": 3,
            "selectionLabel": "Add an entry"
        }
    }]
}
```