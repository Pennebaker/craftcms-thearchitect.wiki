```
{
    "fields": [{
        "group": "Default",
        "name": "Date",
        "handle": "date", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Date",
        // typesettings & everything inside is optional
        "typesettings": {
            "dateTime": "showDate", // or "showTime" or "showBoth"
            "minuteIncrement": 15 // or 30 or 60
        }
    }]
}
```