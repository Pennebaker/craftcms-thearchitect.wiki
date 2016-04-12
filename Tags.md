```
{
    "fields": [{
        "group": "Default",
        "name": "Tags",
        "handle": "tags", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Tags",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
            "source": "taggroup:1", // Needs to be specified after generated. Unless you know the tag ID number.
            "selectionLabel": "Add a tag"
        }
    }]
}
```