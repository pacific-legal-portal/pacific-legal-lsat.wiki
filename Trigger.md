# Trigger

The detailed data design of option-related classes and interface.



## TriggerData

The interface of pure trigger data used to create a new trigger.

### Props

| Name              | Type             | Require  | Description                                                  |
| ----------------- | ---------------- | -------- | ------------------------------------------------------------ |
| id                | number           | Required | Unique identifier of a trigger                               |
| expectedResponses | ResponseItemData | Required | The condition of a trigger. If matched with the user's answer, the trigger will be triggered. |
| action            | any              | Required | Action to be taken by the survey if a trigger is triggered. It has three types:  nextQuestion, nextModule, exit. |
| resultReport      | string           | Required | The result report that should be shown in the result page if the user's answers match the expected response. |
| todo              | any              | Optional | Do now item of a trigger. For now, it's a simple string.      |
| reminder          | any              | Optional | Do later item of a trigger. For now, it's a simple string.    |
| reply             | string           | Optional | The bot's reply to the user's answer if a trigger is triggered. |

 





## Trigger

Trigger class.



### Props

| Name               | Type             | Require  | Description                                                  |
| ------------------ | ---------------- | -------- | ------------------------------------------------------------ |
| _id                | number           | Required | Unique identifier of a trigger                               |
| _expectedResponses | ResponseItemData | Required | The condition of a trigger. If matched with the user's answer, the trigger will be triggered. |
| _action            | any              | Required | Action to be taken by the survey if a trigger is triggered. It has three types:  nextQuestion, nextModule, exit. |
| _resultReport      | string           | Required | The result report that should be shown in the result page if user's answers matches the expected response. |
| _todo              | any[]            | Optional | Do now item of a trigger. For now, it's a simple string.      |
| _reminder          | any[]            | Optional | Do later item of a trigger. For now, it's a simple string.    |
| _reply             | string           | Optional | The bot's reply to the user's answer if a trigger is triggered. |
