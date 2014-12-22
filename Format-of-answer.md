Every theme will receive an object in the format of this JSON-like representation :
```json
"answers": [
    {
    "*title" : "Title of the result",
    "*url" : "URL to the result",
    "*engine" : "Name of engine that found this answer",
    "thumbnail" : "http://www.example.com/thumb.jpg",
    "pubdate": {"Date in the RFC 3339 format : 2014-12-22 00:33:48-0800", "Visual representation of date"},
    "author" : [
        {
        "*name" : "Name of the author",
        "link" : "Link useful for the author (profile)",
        "image" : "Image useful for the author (avatar, PP...)"
        }
    ],
    "images" : [
        {
        "*url" : "URL of the image",
        "thumb_url" : "URL of the thumbnail",
        "title" : "Title of the image",
        "caption" : "text specific to the picture",
        "pubdate": {"Date in the RFC 3339 format", "Visual representation of date"},
        "width" : 1280,
        "height" : 722,
        "licence" : "licence of image"
        }
    ],
    "texts" : [
        {
        "title" : "Title of the text",
        "*body" : "Body of the text",
        "pubdate": {"Date in the RFC 3339 format", "Visual representation of date"},
        }
    ],
    "audios" : [
        {
        "°url" : "URL of a true audio file (*.mp3, *.wav)",
        "°player_url" : "URL of a player instead of the file",
        "thumb_url" : "URL of the thumbnail",
        "pubdate": {"Date in the RFC 3339 format", "Visual representation of date"},
        "name" : "Name to use instead of the filename",
        "length" : 125, // in seconds
        }
    ],
    "videos" : [
        {
        "°url" : "URL of a true video file (*.mp4, *.avi)",
        "°player_url" : "URL of a player instead of the file",
        "thumb_url" : "URL of the thumbnail",
        "pubdate": {"Date in the RFC 3339 format", "Visual representation of date"},
        "name" : "Name to use instead of the filename",
        "width" : 1280,
        "height" : 722,
        "length" : 125, // in seconds
        }
    ],
    "torrents" : [
        {
        "magnet_url" : "URL to the magnet 'file'",
        "torrent_url" : "URL to the torrent file",
        "pubdate": {"Date in the RFC 3339 format", "Visual representation of date"},
        "seed" : 125,
        "peer" : 45,
        "size" : "Visual representation of size (700MB, 850Go...)",
        "no_files" : "Number of files"
        }
    ],
    "maps" : [
        {
        "longitude" : 2.35,
        "latitude" : 48.853,
        "boundingbox" : [48.8155755, 48.902156, 2.224122, 2.4697602],
        "geojson" : {"coordinates": [2.3725025, 48.8654481], "type": "Point"},
        "address" : {"@type": "PostalAddress", "addressLocality": "Seattle","addressRegion" : "WA","postalCode" : "98052", "streetAddress": "20341 Whitworth Institute 405 N. Whitworth"},
        "osm" : {"type" : "way", "id" : 15275508}
        }
    ],
    "codes" : [
        {
        "name" : "Name of the source project",
        "repository" : "Visual representation of the repository 'git://example.com/example.git'",
        "licence" : "licence of code",
        "language" : "main language of project - Java, C++, Python...",
        "files" : [
            {
            "path" : "Path in the repository to the file",
            "filename" : "Name of the file from which the source are extracted",
            "language" : "Java, C++, Python...",
            "pubdate": {"Date in the RFC 3339 format", "Visual representation of date"},
            "*snippets" : [
                {
                "*lines" : [{*lineno : "*code"}]
                }]
            }]
        }
    ]
    }
]
```

Every field marked with `*` is required.  
Either fields marked with `°` are required. It may be both.  
Of course, the marked fields are required if created (you don't have to fill the author name if you haven't created the author field).

Questions:

* @pointhi Should we update the code-part, to be filled with informations about the project if possible, like bugtracker,...?