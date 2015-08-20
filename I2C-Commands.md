
### I2C Commands

#### I2C Config
| Cmd  |
|------|
| 0x50 |

#### I2C Read
| Cmd  | Addr  | Count | Stop |
|------|-------|-------|------|
| 0x51 | 0xXX  | 0xXX  | 0x00/0x01 |

__Fields__  
_Addr_ - I2C Slave address to read from.  
_Count_ - Number of bytes to read from I2C slave.  

#### I2C Write
| Cmd  | Addr | Values Byte 0 | ... | Values Byte n |
|------|------|-----------|-------|-------|
| 0x52 | 0xXX | 0xXX | ... | 0xXX |

__Fields__  
_Addr_ - I2C Slave address to write to,
_Values_ - n bytes to write to slave address

### I2C Responses

#### Response I2C Read
| Cmd  | Values Byte 0 | ... | Values Byte n |
|------|-----------|-------|-------|
| 0x58 | 0xXX | ... | 0xXX |

__Fields__  
_Values_ - n bytes read from slave address
