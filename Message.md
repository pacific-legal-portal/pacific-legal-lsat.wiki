# Message



The detailed data design of message related classes and interface.



## MessageType

Enumerate of message types.

| Enum member     | Value | Description                                                  |
| --------------- | ----- | ------------------------------------------------------------ |
| singleSelect    | 1     | Single select question, select the only option that applies. |
| multiSelect     | 2     | Multi select question, select all options that apply.        |
| autoPlayMessage | 3     | Autoplay message, no options, automatically goes to next message. |





## MessageData

Interface of pure message data, used to create a new message. 

### Props

| Name             | Type        | Required  | Description                                                  |
| ---------------- | ----------- | -------- | ------------------------------------------------------------ |
| type             | MessageType | Required | Tells the type of a message.                                 |
| id               | number      | Required | Unique identifier of a message                               |
| content          | string      | Required | The message content of an introduction information or a question. |
| options          | any         | Required | Options of the message.                                      |
| triggers         | TriggerData | Required | Triggers of the message.                                     |
| defaultTriggerId | number      | Required | The ID of trigger that will be used as default if no trigger is matched. |
| extraInfo        | any         | Optional | The extra information of linked to the message.              |





## Message

Message class. (add some description.)

### Props

| Name              | Type            | Require  | Description                                                  |
| ----------------- | --------------- | -------- | ------------------------------------------------------------ |
| _id               | number          | Required | Unique identifier of a message                               |
| _content          | string          | Required | The message content of an introduct information or a question. |
| _options          | Option          | Required | Options of the message.                                      |
| _triggers         | TriggerData     | Required | Triggers of the message.                                     |
| _defaultTriggerId | number          | Required | The ID of trigger that will be used as default if no trigger is matched. |
| _extraInfo        | any             | Optional | The extra information linked to the message.              |
| responseMatcher   | ResponseMatcher | Required | The response matcher used to check whether a trigger's condition is matched |
| _exclusiveOption  | boolean         | Optional | Temporary property to solve the "Other" option in multi-select question. If true, the responseMatcher for a multi-select question will be partial matcher (MatchPartialResponse). |





### Methods

```typescript
public findTriggerById(id: number)
```



#### Description

The method findTriggerById returns a Trigger object whose ID equals the specific number.



#### Parameters

**id**: The ID of the target trigger to find. The ID is number which is unique to the triggers.



#### Return Value

A Trigger object whose ID matches the given ID.


<br/>
<br/>




```typescript
public findTrigger(responsePath: ResponsePath): Trigger|never
```



#### Description

The method findeTrigger returns a Trigger that should be triggered according to a specific response path.



#### Parameters

**responsePath**: The user's response to the message. (???how to explain it?)



#### Return Value

A Trigger object whose condition is matched by the response matcher under the given response path. If no trigger's condition is matched, return the trigger whose ID equals to the defaultTriggerId of the message.



<br/>
<br/>


```typescript
public getDefaultTrigger()
```



#### Description

The method getDefaultTrigger returns the default Trigger whose ID is the defaultTriggerId of the message.



#### Return Value

A Trigger object whose ID equals to the defaultTriggerId of the message.


<br/>
<br/>

## Subclasses

- AutoPlayMessage

- SingleSelectQuestion

- MultiSelectQuestion