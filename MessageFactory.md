# MessageFactory

The detailed class design of MessageFactory. This class is used to create a new Message from pure MessageData.



#### Methods



```typescript
static createMessageFromData(data: MessageData): Message|never
```



##### Description

The method createMessageFromData creates a new message that generated from the given data. It checks the "type" field in data and creates the corresponding message (AutoPlayMessage, SingleSelectQuestion, MultiSelectQuestion). If failed to create new message, it throws an error.



##### Parameters

**data**: Pure data required by the message to be created.



##### Return Value

A  Subclass object of Message whose value of each properties equals to the corresponding field in the passed in MessageData object. If creating failed, retuning an Error.



