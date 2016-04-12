```
{
    "fields": [{
        "group": "Default",
        "name": "Date",
        "handle": "date", // This line is optional
        "instructions": "This is not a required field.",
        "type": "Date",
        // For PlainText typeSettings & everything inside is optional
        "typeSettings": {
            "dateTime": "showDate", // or "showTime" or "showBoth"
            "minuteIncrement": 15 // or 30 or 60
        }
    }]
}
```