```
{
    "fields": [{
        "group": "Default",
        "name": "Neo Test",
        "handle": "neoTest",
        "instructions": "This is not a required field.",
        "type": "Neo",
        "typesettings": {
            "maxBlocks": 3,
            "blockTypes": {
                "new0": {
                    "sortOrder": "1",
                    "name": "Block A",
                    "handle": "blockA",
                    "maxBlocks": "",
                    "childBlocks": ["blockB"],
                    "topLevel": "1",
                    "fieldLayout": {
                        "Tab 1": [
                            "assets",
                            "categories"
                        ],
                        "Tab 2": [
                            "matrix",
                            "plainText",
                            "richtext"
                        ]
                    }
                },
                "new1": {
                    "sortOrder": "1",
                    "name": "Block B",
                    "handle": "blockB",
                    "maxBlocks": "",
                    "childBlocks": [],
                    "topLevel": "",
                    "fieldLayout": {
                        "Tab 1": [
                            "assets",
                            "categories",
                            "plainText",
                            "richtext"
                        ]
                    }
                }
            }
        }
    }]
}
```