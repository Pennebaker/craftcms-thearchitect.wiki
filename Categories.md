```
{
    "fields": [{
        "group": "Default",
        "name": "Categories",
        "handle": "categories", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Categories",
        // typesettings & everything inside is optional
        "typesettings": {
            "useSingleFolder": false,
            "source": "group:1", // Needs to be specified after generated. Unless you know the group ID number
            "limit": 3,
            "selectionLabel": "Add a category"
        }
    }]
}
```