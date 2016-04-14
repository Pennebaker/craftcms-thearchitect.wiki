```
{
    "entryTypes": [{
        "sectionName": "Single Page",
        "hasTitleField": true,
        "titleLabel": "Title", // If hasTitleField
        "titleFormat": "{section.name|raw}", // If not hasTitleField
        "name": "Page",
        "handle": "page",
        "titleLabel": "CMS Title",
        "fieldLayout": {
            "News Content": [ // This can be any string. It will be the title of tab 1
                "Excerpt", // Use the name of the Field you want to use. However this also assumes you are using unique field names
                "Body"
            ],
            "Meta Data": [ // This can be any string. It will be the title of tab 2
                "SEO Title",
                "SEO Description",
                "OpenGraph Title",
                "OpenGraph Description",
                "OpenGraph Image",
                "OpenGraph URL"
            ]
        },
        "requiredFields": {
            // This part is not currently supported by the plugin
        }
    },
    {
        // The Channel markup is the same as the Structure markup
        "sectionName": "Channel Page",
        "handle": "channelPage",
        "hasTitleField": true,
        "titleLabel": "Title", // If hasTitleField
        "titleFormat": "{section.name|raw}", // If not hasTitleField
        "name": "Page",
        "handle": "page",
        "titleLabel": "CMS Title",
        "fieldLayout": {
            "News Content": [ // This can be any string. It will be the title of tab 1
                "Excerpt", // Use the name of the Field you want to use. However this also assumes you are using unique field names
                "Body"
            ],
            "Meta Data": [ // This can be any string. It will be the title of tab 2
                "SEO Title",
                "SEO Description",
                "OpenGraph Title",
                "OpenGraph Description",
                "OpenGraph Image",
                "OpenGraph URL"
            ]
        },
        "requiredFields": {
            // This part is not currently supported by the plugin
        }
    }]
}
```