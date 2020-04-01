# ResponseItem

The detailed data design of classes and interface for a single response item.



## ResponseItemData

The interface of pure response item data used to create a new ResponseItem. It records the selected options of specific questions and the ID of that question.

### Props

| Name      | Type     | Require  | Description                                                  |
| --------- | -------- | -------- | ------------------------------------------------------------ |
| messageId | number   | Required | The ID of a question answered by the user.                   |
| optionIds | number[] | Required | An array of IDs of options selected (or expected to be selected) by the user of the message with messageId. |

<br/>

<br/>

## ResponseItem

Response item class.

### Props

| Name       | Type     | Require  | Description                                                  |
| ---------- | -------- | -------- | ------------------------------------------------------------ |
| _messageId | number   | Required | The ID of a question answered by the user.                   |
| _optionIds | number[] | Required | An array of IDs of user-selected options of the message with messageId. |

<br/>

### Methods

```typescript
public findResponseOption(optionId: number):boolean
```



#### Description

The method findResponseOption tells whether a specific option ID exists in a response item.



#### Parameters

**optionId**: The ID of the target option to find. The ID is a number which is unique to the option.



#### Return Value

A boolean value. If optionsId exists in _optionIds, return true; otherwise return false.



<br/>

<br/>

## ResponseItemFactory

This class is used to create a new response item from pure ResponseItemData.

### Methods

```typescript
static createResponseItemFromData (responseItemData: ResponseItemData)
```



#### Description

The method createResponseItemFromData creates a new response item generated from the given data.



#### Parameters

**responseItemData**: Pure data required by the response item to be created.



#### Return Value

A Response object whose value of each properties equals to the corresponding field passed the in ResponseItemData object.