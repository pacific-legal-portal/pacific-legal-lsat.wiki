# ResponsePath

The detailed class design of ResponsePath. It represents a path that records the user's input during the processing: the questions the user has taken and the selected options of each question.

<br/>

### Props

| Name          | Type                              | Require  | Description                                                  |
| ------------- | --------------------------------- | -------- | ------------------------------------------------------------ |
| _responseList | ResponseItem[]                    | Required | An array of ResponseItem.                                    |
| _responseMap  | `{ [key: number]: ResponseItem }` | Required | A dictionary of ResponseItem. The key is the ID of a message. It's good for searching for a response item with a specific message ID. |

<br/>

<br/>

### Methods

<br/>

```typescript
public findMessageResponse(messageId: number, optionId: number)
```



#### Description

The method findMessageResponse tells whether a specific option of a message whose ID is messageId is selected by the user.



#### Parameters

**messageId**: The ID of the target message to locate in the `_responseMap`. The ID is a number which is unique to the message.

**optionId**: The ID of the target option to find. The ID is a number which is unique to the option.



#### Return Value

A boolean value. If the user selected the option whose ID is `optionId`, return true; otherwise, return false.

<br/>

<br/>



```typescript
public addResponseItem(responseItem: ResponseItem)
```



#### Description

The method addResponseItem adds a response item to the end of the path.

***Tips***: usually used when a user answered a question and is going to the next question.



#### Parameters

**responseItem**: A response item that records the selected option of a question.



<br/>

<br/>

```typescript
public getMessageOptions(messageId: number): number[]|never
```



#### Description

The method getMessageOptions returns the selected option of a specific message.



#### Parameters

**messageId**: The ID of target message used to located in the  `_responseMap`. 



#### Return Value

A number array of selected option IDs of a given message. If it fails to find the target message, it returns an Error.

