Following content represents the initially desired format of the language recognition output and has been specified by the research team on a private repository.



# Functional Testcases for the Speech Recognition Module

| ID | Spoken Text | Remarks |
|----|-------------|---------|
| U01 | OK Glasses, stop (frame). | "OK Glasses, pause (frame)" |
| U02 | OK Glasses, continue (frame). | |
| U03 | OK Glasses, turn off (display) | |
| U04 | OK Glasses, turn on (display) | |
| U05* | OK Glasses, start (shared) session. |  |
| U06* | OK Glasses, stop (shared) session. |  |
| U07* | OK Glasses, join (shared) session. |  |
| U08* | OK Glasses, leave (shared) session. |  |
| U09 | OK Glasses, start emergency. | User starts emergency at the place she/he is at the moment |
| U10 | OK Glasses, end emergency. |  |
| U11 | OK Glasses, accept emergency (mode). | User decided to go to the emergency place|
| U12 | OK Glasses, leave emergency (mode). | Positinioning should work again for the user |
| U13 | OK Glasses, show temperature (of last three days). |  |
| U14 | OK Glasses, show blood pressure. | Last measurement |
| U15 | OK Glasses, set note, patient john does feels ill, end note | "Ok Glasses, start documentation, ..., end documentation" |
| U16 | OK Glasses, set medication fresh water, two hundered millilitres, and one pill of ibuprofen 600mg, end medication | "OK Glasses, start medication, ..., end medication" |
| U17 | OK Glasses, set medication two hundered millilitres fresh water at eleven o'clock, end medication |  |
| U18 | OK Glasses, change patient to Susann Schmidt. | Backup option for the indoor positioning |
| U19 | OK Glasses, switch to messages | changing to another fragment in the app, "OK Glasses, show messages" |
| U20 | OK Glasses, start (new) message, send it to Anna Adler, please come later to patient Max Meier for a consultation, end (new) message  |  |

_* Maybe not needed as Maries context graph can recognize the need for a shared session by itself_

## Remarks

The following are only example JSON objects. There should be a JSON grammar defined for valid output objects. For example:
- `GLASSES_COMMAND := type, content` 
- `REQUEST_DATA := type, content, ?interval`
- `PROTOCOL := type, content`
- `MEDICATION := type, content [{medicine, quantity, unit}], ?time`
- `REQUEST_PATIENT := type, content`
- `MESSAGE := type, content, to`

## Expected Analysis Results

#### U01

```json
{
  "type": "GLASSES_COMMAND",
  "content": "STOP_FRAME"
}
```

#### U02

```json
{
  "type": "GLASSES_COMMAND",
  "content": "CONTINUE_FRAME"
}
```

#### U03

```json
{
  "type": "GLASSES_COMMAND",
  "content": "TURN_OFF"
}
```

#### U04

```json
{
  "type": "GLASSES_COMMAND",
  "content": "TURN_ON"
}
```

#### U05

```json
{
  "type": "GLASSES_COMMAND",
  "content": "START_SESSION"
}
```

#### U06

```json
{
  "type": "GLASSES_COMMAND",
  "content": "STOP_SESSION"
}
```

#### U07

```json
{
  "type": "GLASSES_COMMAND",
  "content": "JOIN_SESSION"
}
```

#### U08

```json
{
  "type": "GLASSES_COMMAND",
  "content": "LEAVE_SESSION"
}
```

#### U09

```json
{
  "type": "GLASSES_COMMAND",
  "content": "START_EMERGENCY"
}
```

#### U10

```json
{
  "type": "GLASSES_COMMAND",
  "content": "END_EMERGENCY"
}
```

#### U11

```json
{
  "type": "GLASSES_COMMAND",
  "content": "ACCEPT_EMERGENCY"
}
```

#### U12

```json
{
  "type": "GLASSES_COMMAND",
  "content": "LEAVE_EMERGENCY"
}
```

#### U13

```json
{
  "type": "REQUEST_DATA",
  "content": "temperature", 
  "interval": "3d"
}
```

#### U14

```json
{
  "type": "REQUEST_DATA",
  "content": "blood pressure"
}
```

#### U15

```json
{
  "type": "PROTOCOL",
  "content": "patient john doe feels ill"
}
```

#### U16

```json
{
  "type": "MEDICATION", 
  "content":
    [
      {
        "medicine": "fresh water", 
        "quantity": "200", 
        "unit": "millilitres"
      }, 
      {
        "medicine": "ibuprofen 600mg",
        "quantity": "1",
        "unit": "pill"
      }
    ]
}
```

#### U17

```json
{
  "type": "MEDICATION", 
  "time": "11:00", 
  "content":  
    [ 
      {
        "medicine": "fresh water", 
        "quantity": "200", 
        "unit": "millilitres"
      }
    ]
}
```

#### U18

```json
{
  "type": "REQUEST_PATIENT",
  "content": "Susann Schmidt"
}
```

#### U19

```json
{
  "type": "GLASSES_COMMAND",
  "content": "SHOW_MESSAGES"
}
```

#### U20

```json
{
  "type": "MESSAGE",
  "to": "Anna Adler",
  "content": "please come later to patient Max Meier for a consultation"
}
```