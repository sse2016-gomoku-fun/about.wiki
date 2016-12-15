# General

The logs are consist of lines of [JSON](https://zh.wikipedia.org/zh-cn/JSON) encoded structures.

# Common Field:

- `at`: When this log happened, in the format of [Unix Millisecond Timestamp](https://currentmillis.com/) (milliseconds elapsed since 1970-01-01 00:00:00 UTC).

- `type`: The type of this log.

- `lastElapsed`: Total milliseconds consumed by this brain for **previous** log.

# Specific Fields

## type: `debug`

Indicate that this log is shown for debug purpose.

### action: `sendRequest`

Indicate that the system sent a request to the brain (the challenger if `id` is `0` and the opponent if `id` is `1`). The request content sent to the brain is shown in `data` field.

### action: `receiveResponse`

Indicate that the system received a response from the brain (the challenger if `id` is `0` and the opponent if `id` is `1`). The response content received from the brain is shown in `data` field.

### action: `place`

Indicate that the system will place a stone on the board according to brain's response. The field of the stone is indicated by `field` field (`1` = challenger's stone, `2` = opponent's stone).

### action: `roundEnd`

Indicate that the round is going to be ended. The stone of each row and column is shown in `board` field (`0` = no stone, `1` = challenger's stone, `2` = opponent's stone). If there are winning stones, they are shown in `winningStones` field.

### action: `shutdown`

The judge will be exited and the status will be reported back to the system. The status of this round is indicated by `exitCode`:

- 33: Challenger win

- 34: Opponent win

- 35: Draw

- 36: System error
