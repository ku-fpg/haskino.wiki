
### Analog Commands

#### Analog Read Pin
| Cmd  | Pin  |
|------|------|
| 0x40 | 0xXX |

__Fields__  
_Pin_ - Pin to read analog value of.

#### Analog Write Pin
| Cmd  | Pin  | Value |
|------|------|-----------|
| 0x41 | 0xXX | 0xXX |

__Fields__  
_Pin_ - Pin to write the analog value to.  
_Value_ - 0-255

#### Tone
| Cmd  | Pin | Freq LSB | Freq MSB | Dur Byte 0 LSB | Dur Byte 1 | Dur Byte 2 | Dur Byte 3 MSB|
|------|----- |------|------|------|------|------|------|
| 0x42 | 0xXX | 0xXX | 0xXX | 0xXX | 0xXX | 0xXX | 0xXX |

__Fields__  
_Pin_ - Pin to play tone on.  
_Freq_ - Frequency in Hertz, 0 - 16383  
_Dur_ - Duration in Milliseconds, zero means play tone until notone command. 

#### NoTone
| Cmd  | Pin |
|------|----- |
| 0x43 | 0xXX |

__Fields__  
_Pin_ - Pin to stop playing tone on.

### Analog Commands

#### Analog Response Read Pin
| Cmd  | Value LSB | Value MSB |
|------|-----------|-----------|
| 0x48 | 0xXX | 0xXX |

__Fields__  
_Value_ - 0-1023
