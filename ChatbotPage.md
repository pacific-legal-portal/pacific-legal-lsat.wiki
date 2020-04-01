# ChatbotPage

This component works as a controller of the survey, handling all logic related to the user's input.



### Methods



```typescript
public handleSingleSelectResponse(questionId: any, selectedOptionId: any)
```

This method is called when a user selects an option of a single select question. If the the question is active, it will: 

1. call the `markOptionIdSelected` to highlight the selected option.
2. call the `processSelectedOptions` to update the survey and the context data for results.

<br/>

<br/>

```typescript
public handleMultiSelectSubmit(questionId: any)
```

This method is called when a user selects an option from a multi select question. If the the question is active, it will call the `markOptionIdSelected` to highlight the selected option.

<br/>

<br/>

```typescript
public handleMultiSelectSubmit(questionId: any)
```

This method is called when a user clicks the SUBMIT button of a multi select question. If the the question is active and at least one option is selected, it will call the `processSelectedOptions` to update the survey and the context data for results.

<br/>

<br/>

```typescript
public handleMultiSelectSubmit(questionId: any)
```

This method is called when a user clicks the button to request extra information. If the the question is active, it will display the content of extra information and repeat the current question.

<br/>

<br/>

```typescript
public async processSelectedOptions(questionId: any, selectedOptionIds: number[])
```

This method is to update the survey and the context data for results. It:

1. calls `updateResponsePath` to update the responsePath,
2. calls `updateContext`(in [ResultContextProvider](ResultContextProvider) class) to add a result Item to the context,
3. calls  `updateState` to update the message list with a reply and todo item, if exists,
4. calls `getNextAction` to get information about the action the survey should take next,
5. calls `displayNextMessage` to control the survey's performance based on the action information.

<br/>

<br/>

```typescript
private updateResponsePath(responseItem: any)
```

This method is used to add a response item (that records the selected options of a question) to the response path.

<br/>

<br/>

```typescript
private updateState(message: any, todo: any, reminder: any)
```

This method is used to update the message list with a reply, and add a do now or do later item, if they exist, to the corresponding list.

<br/>

<br/>

```typescript
getNextAction(trigger: any)
```

This method used is to get action information from a triggered trigger. 

1. If the action is "exit", return `-1`.
2. If the actions is "nextQuestion", return current sub-module id and next question id.
3. If the action is "nextModule" , return next sub-module id and next question id.

<br/>

<br/>

```typescript
 public displayNextMessage(next: any)
```

This method is used to control the survey's performance based on the information about next action.  

1. If `next` is  `-1`, it converts the result context to base64 string and goes to the results page.
2. Otherwise, it adds the next message to the message list, updates the sub-module, and updates the progress bar. If the next message is an AutoPlayMessage, it will call itself again.

<br/>

<br/>

```typescript
private isInactiveQuestion(questionId: number)
```

This method is used to check whether the user clicked an active question. If the clicked question is the current question, which is the lastest one from the chatbot, it returns `true`. Otherwise it returns `false`.

<br/>

<br/>

```typescript
isEmptySelection()
```

This method is used to check whether the user has selected at least one option when the SUBMIT button of a multi select question is clicked. If so, return `true`; Otherwise return `false`.

<br/>

<br/>

```typescript
public updateProgressBar(index: any) 
```

This method is used to calculate where the user is within a specific sub-module, and updates the progress bar.

<br/>

<br/>

```typescript
public scrollToBottom() 
```

This method is used to scroll the latest message into view. It's called whenever the message list is updated.

