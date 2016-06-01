```
{
    "sections": [{
        "name": "Home Page",
        "handle": "homePage",
        "type": "single",
        "enableVersioning": true,
        "typesettings": {
            "urlFormat": "__home__", // "__home__" string designates homepage
            "template": "home-page"
        }
    },
    {
        "name": "Single Page",
        "handle": "singlePage",
        "type": "single",
        "enableVersioning": true,
        "typesettings": {
            "urlFormat": "{slug}",
            "template": "single-page"
        }
    },
    {
        "name": "Channel Page",
        "handle": "channelPage",
        "type": "channel",
        "enableVersioning": true,
        "typesettings": {
            "hasUrls": true,
            "urlFormat": "channel-page/{slug}", // only needed if "hasUrls"
            "template": "channel-page/_entry" // only needed if "hasUrls"
        }
    },
    {
        "name": "Structure Page",
        "handle": "structurePage",
        "type": "structure",
        "enableVersioning": false,
        "typesettings": {
            "hasUrls": true,
            "urlFormat": "structure-page/{slug}", // only needed if "hasUrls"
            "nestedUrlFormat": "{parent.uri}/{slug}", // only needed if "hasUrls"
            "template": "structure-page/_entry", // only needed if "hasUrls"
            "maxLevels": 2
        }
    }]
}
```