Creating a new Santa accepts two arguments:

1. An array of GPIO pins. These are the wiringpi GPIO numbers. The values of the array can either be integers or objects with `{pin:(int)pin, min:(float)min, max:(float)max}` where min is the idle brightness and max is the maximum brightness (PWM). Min and max are values between 0.0 and 1.0
2. A mysql configuration object (optional)

## Mysql Config

| entry | type | default | explanation |
|---|---|---|---|
| db | string | "pibells" | Database to connect to for stats. |
| user | string | "pibells" | Database user |
| pass | string | "pibells" | Database password |
| bindings | object | { id:"id", year:"year", month:"month", day:"day", hour:"hour", "minute":minute, type:"type", hits:"hits" } | Field mapping for MySQL. Can be changed if you want to name the logging fields differently. |
| table | string | "pibells_log" | Name of table to use. Table is auto created on app start. |
| host | string | "localhost" | Host of stats database |

## Santa config

Before running new pibells.Santa, you can run pibells.configure( obj options )

| entry | type | default | explanation |
|---|---|---|---|
| nohost | boolean | false | If set to true, the web server will not spawn |
| nosocket | boolean | false | If set to true, the socket server will not spawn |
| nogpio | boolean | false | If set to true, GPIOs will not be used on santa |
| port | integer | 8080 | Sets the port to use for http requests, UDP, and websockets |

