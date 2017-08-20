# Yapi

A simple web-api that serves as the data-feeder to yrock mobile from the yrock website. This page discusses the processes of consuming the web-api.

## Host check

This process checks availability of the host. (If it is alive)

| Method |      URL |
|----------|:-------------:|
| GET |  [HOST]/api/host_check |

### Sample output

```html
Yapi.Web 0.0.0.1
```

## Series

This is the process where the device gets the available serieses.

| Method |      URL |
|----------|:-------------:|
| GET |  [HOST]/api/series |

### Sample output

```json
[
    {
        "Id": 1386,
        "Title": "Living Leaving",
        "Date": "2017-08-20T10:42:45.0442511+08:00",
        "Sermons": 1
    },
    {
        "Id": 1381,
        "Title": "Church 101",
        "Date": "2017-08-20T10:42:43.3377374+08:00",
        "Sermons": 0
    },
    {
        "Id": 1055,
        "Title": "DNA",
        "Date": "2017-08-20T10:42:41.6490532+08:00",
        "Sermons": 5
    }
]
```
    
## Series sermons

This process gets the sermons in the the series

| Method |      URL |
|----------|:-------------:|
| GET |  [HOST]/api/series/[SERIES_ID] |

- You need to provide the ```series_id``` on the url
- ```series_id``` is provided upon retrieving the list of series
     - can be identified as ```Id```

### Sample response

```json
[
    {
        "Id": 1372,
        "Series": "DNA",
        "Title": "The Noblest Act: To be a Servant-Leader",
        "Date": "2017-07-30T00:00:00"
    },
    {
        "Id": 1368,
        "Series": "DNA",
        "Title": "Place to Grow : Church and Word of God",
        "Date": "2017-07-23T00:00:00"
    },
    {
        "Id": 1361,
        "Series": "DNA",
        "Title": "Opportunity to love : Your Mission Field",
        "Date": "2017-07-16T00:00:00"
    },
    {
        "Id": 1092,
        "Series": "DNA",
        "Title": "A Place to Grow : Life Group",
        "Date": "2017-07-09T00:00:00"
    },
    {
        "Id": 1056,
        "Series": "DNA",
        "Title": "Discipleship Journey",
        "Date": "2017-07-02T00:00:00"
    }
]
```

## Sermon

This process gets the the sermon detail

| Method |      URL |
|----------|:-------------:|
| GET |  [HOST]/api/sermon/[SERMON_ID] |

- You need to provide the ```sermon_id``` on the url
- ```sermon_id``` is provided upon retrieving the list of sermons
     - can be identified as ```Id```

### Sample response

```json
{
    "Title": "Discipleship Journey",
    "Date": "2017-07-02T00:00:00",
    "Body": "<p>What is a DNA</p>\n\n<p>..."
}
```