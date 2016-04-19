```
{
    "fields": [{
        "group": "Default",
        "name": "Assets",
        "handle": "assets", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Assets",
        // typesettings & everything inside is optional
        "typesettings": {
            "useSingleFolder": false,
            "sources": [], // Needs to be specified after generated.
            "defaultUploadLocationSource": "path/to/subfolder",
            "restrictFiles": false,
            "allowedKinds": [
                "image",
                "PDF"
            ],
            "limit": 3,
            "viewMode": "list", // or "large"
            "selectionLabel": "Add an asset"
        }
    }]
}
```