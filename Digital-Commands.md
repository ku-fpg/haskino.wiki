
### Digital Commands

#### Digital Read Pin
| Cmd  | Pin  |
|------|------|
| 0x30 | 0xXX |

__Fields__  
_Pin_ - Pin to read digital value of.

#### Digtial Write Pin
| Cmd  | Pin  | Value     |
|------|------|-----------|
| 0x31 | 0xXX | 0x00/0x01 |

__Fields__  
_Pin_ - Pin to write the digital value to.
_Value_ - 0x00 - LOW, 0x01 - HIGH

### Digital Responses

#### Digital Response Read Pin
| Cmd  | Value     |
|------|-----------|
| 0x38 | 0x00/0x01 |

__Fields__  
_Value_ - 0x00 - LOW, 0x01 - HIGH
