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
            "source": "", // Use the handle of the CategoryGroup
            "limit": 3,
            "selectionLabel": "Add a category"
        }
    }]
}
```