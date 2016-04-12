```
{
    "fields": [{
        "group": "Default",
        "name": "Checkboxes",
        "handle": "checkboxes", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Checkboxes",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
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