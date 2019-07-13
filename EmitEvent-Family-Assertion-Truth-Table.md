### .emitEvent()
| Assertion method | Event name matched | Argument matched | Assertion result |
| --- | --- | --- | --- |
| **.emitEvent()** | _**Yes**_  | _**N/A**_  | _**Pass**_ |
| | No | N/A | Fail |
| **.not.emitEvent()** | Yes | N/A | Fail |
| | _No_ | _N/A_ | _**Pass**_ |

### .emitEvent().withEventArgs() and .emitEventWithArgs()
| Assertion method | Event name matched | Argument matched | Assertion result |
| --- | --- | --- | --- |
| **.emitEvent().withEventArgs()** | _**Yes**_ | _**Yes**_ | _**Pass**_ |
| | Yes | No | Fail |
| | No | Yes | Fail |
| | No | No | Fail |
| **.emitEventWithArgs()** | _**Yes**_ | _**Yes**_  | _**Pass**_ |
| | Yes | No | Fail |
| | No | Yes | Fail |
| | No | No | Fail |

Remarks: `.emitEventAt()` and `.emitEventWithArgsAt()` has similar behaviour except it is asserting a particular event log position

### .emitEvent().not.withEventArgs() and .not.emitEventWithArgs()
| Assertion method | Event name matched | Argument matched | Assertion result |
| --- | --- | --- | --- |
| **.emitEvent().not.withEventArgs()** | Yes | Yes | Fail |
| | _**Yes**_ | _**No**_ | _**Pass**_ |
| | No | Yes | Fail |
| | No | No | Fail |
| **.not.emitEventWithArgs()** | Yes | Yes | Fail |
| | _**Yes**_  | _**No**_ | _**Pass**_ |
| | _**No**_ | _**Yes**_ | _**Pass**_ |
| | _**No**_ | _**No**_ | _**Pass**_ |

Remarks: `.emitEventAt()` and `.emitEventWithArgsAt()` has similar behaviour except it is asserting a particular event log position

### Others
| Assertion method | Event name matched | Argument matched | Assertion result |
| --- | --- | --- | --- |
| **.not.emitEvent().withEventArgs()** | N/A | N/A | N/A |
| **.not.emitEvent().not.withEventArgs()** | N/A | N/A | N/A |

Remarks: `.not` property before `.emitEvent()` is not supported

