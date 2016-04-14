```
{
    "fields": [{
        "group": "Default",
        "name": "Dropdown",
        "handle": "dropdown", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Dropdown",
        // typesettings & everything inside is optional
        "typesettings": {
            "options": [
                {
                    "label": "Red",
                    "value": "red",
                    "default": false
                },
                {
                    "label": "Green",
                    "value": "green",
                    "default": true
                },
                {
                    "label": "Blue",
                    "value": "blue",
                    "default": false
                }
            ]
        }
    }]
}
```