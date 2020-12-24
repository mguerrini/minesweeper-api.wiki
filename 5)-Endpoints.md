The base URL for the services deployed in heroku is https://mguerrini-minesweeper-api.herokuapp.com/

All the endpoints, when an error occurs, return the following structure:

```
{
  "code": 400,
  "status": "bad_request",
  "error": "invalid value",
  "description": "The user id is mandatory"
}
```

# New Game

- Path: `minesweeper/users/:user_id/games`
- Rest verb: POST
- Request:
```
{
    "rows" : 2,
    "columns" : 2,
    "mines" : 1
}
```
- Responses:
  - 400: Bad Request with the description of the error.
  - 201: Game Created
```
{
  "id":"dc635982bdfb4e1e8aca5d214f860189",
  "start_time":"0001-01-01T00:00:00Z",
  "finish_time":"0001-01-01T00:00:00Z",
  "status":"GameStatus_Created",
  "board":{
    "row_count":2,
    "col_count":2,
    "mines_count":1,
    "cells":[
      [
        {
          "type":"CellType_Unknown",
          "row":0,
          "col":0,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        },
        {
          "type":"CellType_Unknown",
          "row":0,
          "col":1,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        }
      ],
      [
        {
          "type":"CellType_Unknown",
          "row":1,
          "col":0,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        },
        {
          "type":"CellType_Unknown",
          "row":1,
          "col":1,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        }
      ]
    ]
  }
} 
```

# Reveal Cell

- Path: `minesweeper/users/:user_id/games/:game_id/reveal`
- Rest verb: PUT
- Request:
```
{
    "row" : 2,
    "col : 2
}
```
- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK
```
{
  "id":"dc635982bdfb4e1e8aca5d214f860189",
  "start_time":"2020-12-23T20:32:45.493014275Z",
  "finish_time":"0001-01-01T00:00:00Z",
  "status":"GameStatus_Playing",
  "board":{
    "row_count":2,
    "col_count":2,
    "mines_count":1,
    "cells":[
      [
        {
          "type":"CellType_Number",
          "row":0,
          "col":0,
          "is_revealed":true,
          "mark":"CellMarkType_None",
          "number":1
        },
        {
          "type":"CellType_Unknown",
          "row":0,
          "col":1,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        }
      ],
      [
        {
          "type":"CellType_Unknown",
          "row":1,
          "col":0,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        },
        {
          "type":"CellType_Unknown",
          "row":1,
          "col":1,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        }
      ]
    ]
  }
}
```

# Mark Cell

- Path: `minesweeper/users/:user_id/games/:game_id/mark`
- Rest verb: PUT
- Request:
```
{
    "row" : 2,
    "col : 2,
    "none": false,
    "flag": true,
    "question": false
}
```
- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK
```
{
  "id":"dc635982bdfb4e1e8aca5d214f860189",
  "start_time":"2020-12-23T20:32:45.493014275Z",
  "finish_time":"0001-01-01T00:00:00Z",
  "status":"GameStatus_Playing",
  "board":{
    "row_count":2,
    "col_count":2,
    "mines_count":1,
    "cells":[
      [
        {
          "type":"CellType_Number",
          "row":0,
          "col":0,
          "is_revealed":true,
          "mark":"CellMarkType_None",
          "number":1
        },
        {
          "type":"CellType_Unknown",
          "row":0,
          "col":1,
          "is_revealed":false,
          "mark":"CellMarkType_Flag",
          "number":-1
        }
      ],
      [
        {
          "type":"CellType_Unknown",
          "row":1,
          "col":0,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        },
        {
          "type":"CellType_Unknown",
          "row":1,
          "col":1,
          "is_revealed":false,
          "mark":"CellMarkType_None",
          "number":-1
        }
      ]
    ]
  }
}
```

# Get Game

- Path: `minesweeper/users/:user_id/games/:game_id`
- Rest verb: GET

- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK
```
{
    "id": "dc635982bdfb4e1e8aca5d214f860189",
    "start_time": "2020-12-23T20:32:45.493014275Z",
    "finish_time": "2020-12-23T20:38:44.727248497Z",
    "status": "GameStatus_Won",
    "board": {
        "row_count": 2,
        "col_count": 2,
        "mines_count": 1,
        "cells": [
            [
                {
                    "type": "CellType_Empty",
                    "row": 0,
                    "col": 0,
                    "is_revealed": true,
                    "mark": "CellMarkType_None",
                    "number": -1
                },
                {
                    "type": "CellType_Mine",
                    "row": 0,
                    "col": 1,
                    "is_revealed": true,
                    "mark": "CellMarkType_Flag",
                    "number": -1
                }
            ],
            [
                {
                    "type": "CellType_Empty",
                    "row": 1,
                    "col": 0,
                    "is_revealed": true,
                    "mark": "CellMarkType_None",
                    "number": -1
                },
                {
                    "type": "CellType_Empty",
                    "row": 1,
                    "col": 1,
                    "is_revealed": true,
                    "mark": "CellMarkType_None",
                    "number": -1
                }
            ]
        ]
    }
}
```

# Get Games By User Id

- Path: `minesweeper/users/:user_id/games`
- Rest verb: GET

- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK
```
[
  {
    "id":"dc635982bdfb4e1e8aca5d214f860189",
    "start_time":"2020-12-23T20:32:45.493014275Z",
    "finish_time":"2020-12-23T20:38:44.727248497Z",
    "status":"GameStatus_Won",
    "board":{
      "row_count":2,
      "col_count":2,
      "mines_count":1,
      "cells":[
        [
          {
            "type":"CellType_Empty",
            "row":0,
            "col":0,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":-1
          },
          {
            "type":"CellType_Mine",
            "row":0,
            "col":1,
            "is_revealed":true,
            "mark":"CellMarkType_Flag",
            "number":-1
          }
        ],
        [
          {
            "type":"CellType_Empty",
            "row":1,
            "col":0,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":-1
          },
          {
            "type":"CellType_Empty",
            "row":1,
            "col":1,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":-1
          }
        ]
      ]
    }
  },
  {
    "id":"5f5b1741a0584e96b44b8b1bc152cdd3",
    "start_time":"2020-12-23T20:44:11.685389567Z",
    "finish_time":"0001-01-01T00:00:00Z",
    "status":"GameStatus_Playing",
    "board":{
      "row_count":2,
      "col_count":3,
      "mines_count":1,
      "cells":[
        [
          {
            "type":"CellType_Empty",
            "row":0,
            "col":0,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":-1
          },
          {
            "type":"CellType_Number",
            "row":0,
            "col":1,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":1
          },
          {
            "type":"CellType_Unknown",
            "row":0,
            "col":2,
            "is_revealed":false,
            "mark":"CellMarkType_None",
            "number":-1
          }
        ],
        [
          {
            "type":"CellType_Empty",
            "row":1,
            "col":0,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":-1
          },
          {
            "type":"CellType_Number",
            "row":1,
            "col":1,
            "is_revealed":true,
            "mark":"CellMarkType_None",
            "number":1
          },
          {
            "type":"CellType_Unknown",
            "row":1,
            "col":2,
            "is_revealed":false,
            "mark":"CellMarkType_None",
            "number":-1
          }
        ]
      ]
    }
  }
]
```

# Show Game

- Path: `minesweeper/users/:user_id/games/:game_id/show`
- Rest verb: GET

- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK
```
{
    "id": "aaad1eb050ee4d8395406efa0cdf7e4c",
    "start_time": "0001-01-01T00:00:00Z",
    "finish_time": "0001-01-01T00:00:00Z",
    "status": "GameStatus_Created",
    "board": {
        "row_count": 2,
        "col_count": 3,
        "mines_count": 1,
        "cells": [
            [
                {
                    "type": "CellType_Empty",
                    "row": 0,
                    "col": 0,
                    "is_revealed": false,
                    "mark": "CellMarkType_None",
                    "number": -1
                },
                {
                    "type": "CellType_Number",
                    "row": 0,
                    "col": 1,
                    "is_revealed": false,
                    "mark": "CellMarkType_None",
                    "number": 1
                },
                {
                    "type": "CellType_Mine",
                    "row": 0,
                    "col": 2,
                    "is_revealed": false,
                    "mark": "CellMarkType_None",
                    "number": -1
                }
            ],
            [
                {
                    "type": "CellType_Empty",
                    "row": 1,
                    "col": 0,
                    "is_revealed": false,
                    "mark": "CellMarkType_None",
                    "number": -1
                },
                {
                    "type": "CellType_Number",
                    "row": 1,
                    "col": 1,
                    "is_revealed": false,
                    "mark": "CellMarkType_None",
                    "number": 1
                },
                {
                    "type": "CellType_Number",
                    "row": 1,
                    "col": 2,
                    "is_revealed": false,
                    "mark": "CellMarkType_None",
                    "number": 1
                }
            ]
        ]
    }
}
```

# Delete Game

- Path: `minesweeper/users/:user_id/games/:game_id`
- Rest verb: DELETE

- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK


# Delete All User's Games

- Path: `minesweeper/users/:user_id/games`
- Rest verb: DELETE

- Responses:
  - 400: Bad Request with the description of the error.
  - 200: OK
