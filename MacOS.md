# MacOS

## Spotify und Karabiner

In Spotify gibt es zum Vor-und Zurückspulen die Tastenkombination *Command+Shift+Arrow*. Die Pfeiltaste soll ausreichen und *Command+Shift* automatisch mitdrücken, aber nur wenn Spotify im Vordergrund ist.

### Ausführung

In *~/.config/karabiner/karabiner.json*, nach `"complex_modifications"`:

```json
"rules": [
    {
        "description": "Right to Command+Shift+Right",
        "manipulators": [
            {
                "from": {
                    "key_code": "right_arrow"
                },
                "to": [
                    {
                        "key_code": "right_arrow",
                        "modifiers": [
                            "shift",
                            "command"
                        ]
                    }
                ],
                "type": "basic",
                "conditions": [
                    {
                        "type": "frontmost_application_if",
                        "bundle_identifiers": [
                        "^com\\.spotify\\.client$"
                        ]
                    }
                ]
            }
        ]
    },
    {
        "description": "Left to Command+Shift+Left",
        "manipulators": [
            {
                "from": {
                    "key_code": "left_arrow"
                },
                "to": [
                    {
                        "key_code": "left_arrow",
                        "modifiers": [
                            "shift",
                            "command"
                        ]
                    }
                ],
                "type": "basic",
                "conditions": [
                    {
                        "type": "frontmost_application_if",
                        "bundle_identifiers": [
                        "^com\\.spotify\\.client$"
                        ]
                    }
                ]
            }
        ]
    }
]
```

## Video in Gif umwandeln

1. Mit Blender bearbeiten und Framerate lassen.

2. Mit ffmpeg in PNGs umwandeln:

```
mkdir frames
ffmpeg -i input.mp4 -r 15 frames/%04d.png
```

3. Mit gifski in GIF umwandeln:

```
gifski -o output.gif -r 15 frames/*.png
```

## Download folder of Github project

I want to download the folder

```
https://github.com/flutter/website/tree/main/examples/_animation
```

For this I replace *tree/main* with *trunk* and enter:

```
svn export https://github.com/flutter/website/trunk/examples/_animation
```

## News


