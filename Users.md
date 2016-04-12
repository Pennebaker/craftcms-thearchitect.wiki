```
{
    "fields": [{
        "group": "Default",
        "name": "Users",
        "handle": "users", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Users",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
            "sources": ["admins", "group:1"], // Needs to be specified after generated. Unless you know the group ID number. To select Admins use the string "admins".
            "selectionLabel": "Add a user"
        }
    }]
}
```