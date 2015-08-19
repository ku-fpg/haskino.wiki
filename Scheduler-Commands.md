
### Scheduler Commands

#### Create Task
| Cmd  | TaskID| Size LSB | Size MSB |
|------|-------|----------|----------|
| 0xA0 | 0xXX  | 0xXX     | 0xXX     |

__Fields__  
_TaskID_ - Task ID of task to create.  
_Size_ - Number of bytes to read from I2C slave.  

#### Delete Task
| Cmd  | TaskID|
|------|-------|
| 0xA1 | 0xXX  |

__Fields__  
_TaskID_ - Task ID of task to delete.

#### Add To Task
| Cmd  | TaskID| Prog Byte 0 | ... | Prog Byte n |
|------|-------|------|------|------|
| 0xA2 | 0xXX  | 0xXX | ... | 0xXX |

__Fields__  
_TaskID_ - Task ID of task to schedule to run.  
_Prog_ - Program data to add to the program (up to Max Frame size - 3)

#### Schedule Task
| Cmd  | TaskID|Millis Byte 0 LSB | Millis Byte 1 | Millis Byte 2 | Millis Byte 3 MSB|
|------|-------|------|------|------|------|
| 0xA3 | 0xXX  | 0xXX | 0xXX | 0xXX | 0xXX |

__Fields__  
_TaskID_ - Task ID of task to schedule to run.  
_Millis_ - Number of milliseconds in the future to start the task execution.

#### Query Task
| Cmd  | TaskID|
|------|-------|
| 0xA4 | 0xXX  |

__Fields__  
_TaskID_ - Task ID of task to query status.

#### Query All Task
| Cmd  |
|------|
| 0xA5 |

__Fields__  
_None_

#### Scheduler Reset
| Cmd  |
|------|
| 0xA6 |

__Fields__  
_None_

### Scheduler Responses

#### Response Query Task
| Cmd  | Size LSB | Size MSB | Length LSB | Length MSB |
|------|----------|-------|-------|-------|
| 0xA7 | 0xXX | 0xXX | 0xXX | 0xXX |

| Pos LSB | Pos MSB |Millis Byte 0 LSB | Millis Byte 1 | Millis Byte 2 | Millis Byte 3 MSB|
|----------|-------|-------|-------|-------|-------|
| 0xXX | 0xXX | 0xXX | 0xXX | 0xXX | 0xXX | 0xXX | 0xXX |

__Fields__  
_Size_ - Allocated size in bytes of storage for task  
_Length_ - Current length in bytes of program data for task  
_Pos_ - Current execution position of task in bytes from start program data  
_Millis_ - Number of milliseconds, in board time, to start the task execution.

#### Response Query All Tasks
| Cmd  | Task IDs Byte 0 | ... | Task IDs Byte n |
|------|-----------|-------|-------|
| 0xA8 | 0xXX | ... | 0xXX |

__Fields__  
_Task IDs_ - n bytes that list all of the created Task ID's
