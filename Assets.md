```
{
    "fields": [{
        "group": "Default",
        "name": "Assets",
        "handle": "assets", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Assets",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
            "useSingleFolder": false,
            "sources": [], // Needs to be specified after generated.
            "defaultUploadLocationSource": "path/to/subfolder",
            "restrictFiles": false,
            "limit": 3,
            "viewMode": "list", // or "large"
            "selectionLabel": "Add an asset"
        }
    }]
}
```