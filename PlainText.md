```
{
    "fields": [{
        "group": "Default",
        "name": "Plain Text",
        "handle": "plainText", // This line is optional
        "instructions": "This is not a required field.",
        "type": "PlainText",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
            "placeholder": "",
            "maxLength": 30,
            "multiline": false // Allow line breaks
        }
    }]
}
```