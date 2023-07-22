AIPlaymaker provides a RESTful API for receiving game boards and returning optimal moves. This API is designed to interact with two main game resources: Tic Tac Toe and Connect Four. Let's delve into the endpoints and how to use them:

# Tic Tac Toe

## POST `/tictactoe/<string:action>`

This endpoint allows you to make a POST request to play Tic Tac Toe game. The `action` parameter in the URL path must be either "move" or "moves". 

### Parameters:

- `action` (string, required): It specifies the kind of operation to perform. This must be either "move" or "moves".

- `strategy` (string, optional): It can be used to specify the strategy the AI uses to select the next move. It can either be "ml" (for machine learning) or not provided (for algorithmic strategy).

### Body:

- `board` (array of strings, required): The current state of the game board.

### Example Requests:

#### Single Best Move (Using Algorithmic Strategy)

```json
POST /tictactoe/move
{
  "board": ["X", "O", "X", "", "", "O", "", "X", ""]
}
```

#### Single Best Move (Using Machine Learning Strategy)

```json
POST /tictactoe/move?strategy=ml
{
  "board": ["X", "O", "X", "", "", "O", "", "X", ""]
}
```

#### Multiple Best Moves (Only for Algorithmic Strategy)

```json
POST /tictactoe/moves
{
  "board": ["X", "O", "X", "", "", "O", "", "X", ""]
}
```

### Responses:

- The response for a "move" action will be a JSON object containing the index of the best move (`move`) and the state of the game board after that move (`post_move_board`).
- The response for a "moves" action will be a list of JSON objects, each containing the index of a possible move (`move`) and the state of the game board after that move (`post_move_board`).

### Example Response (Single Best Move):

```json
{
  "move": 3,
  "post_move_board": ["X", "O", "X", "O", "", "O", "", "X", ""]
}
```

### Example Response (Multiple Best Moves):

```json
[
  {
    "move": 3,
    "post_move_board": ["X", "O", "X", "O", "", "O", "", "X", ""]
  },
  {
    "move": 4,
    "post_move_board": ["X", "O", "X", "", "O", "O", "", "X", ""]
  }
]
```

Note: In the board representation, an empty string represents an empty cell on the game board, while "X" and "O" represent player moves. Always make sure to correctly represent your game board in your requests.

# Connect Four

Here's how you can use the Connect Four (C4) API:

### POST /connectfour/move

This endpoint allows you to get the next optimal move for a Connect Four game based on the current state of the board.

#### Parameters

- `board` (required): A 1D representation of the Connect Four board, either as a list of strings or a string. This board should contain a representation of 6 rows and 7 columns for a total of 42 cells. Each cell should contain a string representing its state:
  - " " (empty)
  - "1" (player 1)
  - "2" (player 2)
- `dimension` (optional): A tuple specifying the dimensions of the board. The default value is (6, 7), representing 6 rows and 7 columns.

#### Request Body

```json
{
  "board": "                             12      1       1       2       "
}
```

In the example above, the board is represented as a string with 42 characters (6 rows * 7 columns). Empty cells are represented with " ", player 1's pieces with "1", and player 2's pieces with "2". The first 6 characters represent the first column from top to bottom, the next 6 characters the second column, and so on.

The `board` can also be represented as a list of strings:

```json
{
  "board": [" ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", " ", "1", "2", " ", " ", " ", "1", " ", " ", " ", " ", "1", " ", " ", " ", "2", " ", " "]
}
```

#### Response

The response will be a JSON object containing the next optimal move for the player whose turn it is, and the state of the board after making that move.

```json
{
  "move": 2,
  "post_move_board": "                             12      1       1       2      1"
}
```

In this response, the `move` value indicates the column in which the next piece should be placed (0-indexed from left to right). The `post_move_board` is the new state of the board after placing that piece.

Please note, the board state should always be passed in the same format as it was originally passed to the API, i.e., if you passed the board as a list originally, it should continue to be passed as a list.

#### Errors

The API will return a `400 Bad Request` error if:
- The `board` is not included in the request.
- The `board` does not represent a valid Connect Four board.
- The `action` parameter is not "move".

The API will return a `500 Internal Server Error` if the game has already been won or if there are no possible moves left.
