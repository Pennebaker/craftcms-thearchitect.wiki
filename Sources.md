```
{
    "sources": [{
        "name": "Media",
        "handle": "media",
        "type": "Local",
        "settings": {
            "path": "media",
            "url": "/media"
        },
        "fieldLayout": {
            "Properties": [ // Can be named anything this is the Tab Title
                // Use field names below to specify what fields go in this tab
                "Alt Text",
                "Caption"
            ]
        }
    }, {
        "name": "Media",
        "handle": "media",
        "type": "S3", // or "GoogleCloud"
        "settings": {
            "keyId": "",
            "secret": "",
            "bucket": "",
            "subfolder": "",
            "urlPrefix": "",
            "expiresAmount": "",
            "expiresPeriod": "seconds" // or "minutes" or "hours" or "days" or "month" or "years"
        },
        "fieldLayout": {
            "Properties": [ // Can be named anything this is the Tab Title
                // Use field names below to specify what fields go in this tab
                "Alt Text",
                "Caption"
            ]
        }
    }, {
        "name": "Media",
        "handle": "media",
        "type": "Rackspace",
        "settings": {
            "username": "",
            "apiKey": "",
            "region": "",
            "container": "",
            "subfolder": "",
            "urlPrefix": ""
        },
        "fieldLayout": {
            "Properties": [ // Can be named anything this is the Tab Title
                // Use field names below to specify what fields go in this tab
                "Alt Text",
                "Caption"
            ]
        }
    }]
}
```