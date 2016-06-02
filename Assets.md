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
            "sources": [], // Use the handle of the AssetSource or use "*" instead of array for all
            "defaultUploadLocationSource": "assetHandle", // if not useSingleFolder
            "defaultUploadLocationSubpath": "path/to/subfolder", // if not useSingleFolder
            "singleUploadLocationSource": "assetHandle", // if useSingleFolder
            "singleUploadLocationSubpath": "path/to/subfolder", // if useSingleFolder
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