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
            "defaultUploadLocationSource": "1", // Asset Source ID Probably change after field creation unless you know it.
            "defaultUploadLocationSubpath": "path/to/subfolder",
            "restrictFiles": true,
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