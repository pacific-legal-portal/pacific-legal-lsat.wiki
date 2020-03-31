# ChatbotPage

This component works as a controller of the survey, handling all logic related to user input.



### Methods



```typescript
public handleSingleSelectResponse(questionId: any, selectedOptionId: any)
```

This method is called when a user select an option of a single select question. If the the question is active, it will: 

1. call the `markOptionIdSelected` to highlight the selected option.
2. call the `processSelectedOptions` to update the survey and the context data for results.

<br/>

<br/>

```typescript
public handleMultiSelectSubmit(questionId: any)
```

This method is called when a user select an option of a multi select question. If the the question is active, it will call the `markOptionIdSelected` to highlight the selected option.

<br/>

<br/>

```typescript
public handleMultiSelectSubmit(questionId: any)
```

This method is called when a user click the SUBMIT button of a multi select question. If the the question is active and at least one options is selected, it will call the `processSelectedOptions` to update the survey and the context data for results.

<br/>

<br/>

```typescript
public handleMultiSelectSubmit(questionId: any)
```

This method is called when a user click the button to request an extra information. If the the question is active, it will display the content of extra information and repeat the current question.

<br/>

<br/>

```typescript
public async processSelectedOptions(questionId: any, selectedOptionIds: number[])
```

This method is to update the survey and the context data for results. It:

1. calls `updateResponsePath` to update the responsePath,
2. calls `updateContext`(in [ResultContextProvider](ResultContextProvider) class) to add a result Item to the context,
3. calls  `updateState` to update the message list with a reply and todo item, if exist,
4. calls `getNextAction` to get information about the action the survey should take next,
5. calls `displayNextMessage` to control the survey's perfomance based on the action information.

<br/>

<br/>

```typescript
private updateResponsePath(responseItem: any)
```

This method is to add a response item, that records the selected options of a question, to the response path.

<br/>

<br/>

```typescript
private updateState(message: any, todo: any, reminder: any)
```

This method is to update the message list with a reply, and add a do now or do later item, if exist, to the corresponding list.

<br/>

<br/>

```typescript
getNextAction(trigger: any)
```

This method is to get action information of a triggered trigger. 

1. If the action is "exit", return `-1`.
2. If the actions is "nextQuestion", return current sub-module id and next question id.
3. If the action is "nextModule" , return next sub-module id and next question id.

<br/>

<br/>

```typescript
 public displayNextMessage(next: any)
```

This method is to control the survey's perfomance based on the information about next action.  

1. If `next` is  `-1`, it converts the result context to base64 string and goes to the result page.
2. Otherwise, it adds the next message to the message list, updates the sub-module, and update the progress bar. If the next message is an AutoPlayMessage, it will call itself again.

<br/>

<br/>

```typescript
private isInactiveQuestion(questionId: number)
```

This method is to check whether the user clicks an acitve question. If the clicked question is the current question, which is the lastest one from the chatbot, it returns `true`. Otherwise it returns `false`.

<br/>

<br/>

```typescript
isEmptySelection()
```

This method is to check whether the user has selected at least one option when the SUBMIT button of a multi select question is clicked. If so, return `true`; Otherwise reutrn `false`.

<br/>

<br/>

```typescript
public updateProgressBar(index: any) 
```

This method is to calculate where is the user in a specific sub-module, and update the progress bar.

<br/>

<br/>

```typescript
public scrollToBottom() 
```

This method is to scroll the latest message into view. It's called whenever the message list is updated.

