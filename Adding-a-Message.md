# Adding a Message



To create a new message, you should first translate the message script into [MessageData](Message_Data), then create a new Message from it using [MessageFactory](Message_Factory). 

There are three different types of messages, indicated by `type` ([MessageType](Message_Type)).

Each question has a unique question id, as well as each option and trigger ids. If manually creating a new message, the id follows the pattern below:

```
question id: 1
option id: 100, 101, 102, ...
trigger id: 110, 111, 112, ...
```





### Adding a New Autoplay Message

A autoplay message has no options. It only has a default trigger that would automatically direct to the next question.

```typescript
// an example of Autoplay Message data
let data: MessageData {
      id: 61,
      type: MessageType.autoPlayMessage,
      content: "Hi there! I am your virtual assistant, Leo, and I will be helping you through your self-assessment. During our chat, I will help you create a personalized to-do list based on your answers.",
      options: [], // empty, not options
      triggers: [
        {
          id: 6110,
          expectedResponses: {
            messageId: 61,
            optionIds: [] // emplty, doesn't need to match any option
          },
          action: {
            type: 'nextQuestion',
            nextQuestionId: 1
          },
          resultReport: ''
        }
      ],
      defaultTriggerId: 6110
}

// create new message from data
let newMessage: Message = MessageFactory.createMessageFromData(data)
```





### Adding a New Single Select Message

```typescript
// an example of Single Select Message Data
let data: Messagedata {
      id: 1,
      type: MessageType.singleSelect,,
      content: 'question content',
      options: [
        {
          id: 101,
          label: 'Yes'
        },
        {
          id: 100,
          label: 'No'
        }
      ],
      triggers: [
        {
          id: 110,
          expectedResponses: {
            messageId: 1,
            optionIds: [
              100
            ]
          },
          action: {
            type: 'nextModule',
            nextModuleId: 1,
            nextQuestionId: 3
          },
          resultReport: 'result report to answer no',
          todo: 'todo item',
          reply: 'some reply to answer no'
        },
        {
          id: 111,
          expectedResponses: {
            messageId: 1,
            optionIds: [
              101
            ]
          },
          action: {
            type: 'nextQuestion',
            nextQuestionId: 2
          },
          resultReport: 'result report to answer yes',
          reply: 'some result to answer yes'
        }
      ],
      defaultTriggerId: 111,
      extraInfo: {
        title: 'extra info title',
        content: "extra info content",
      }
}

 // create new message from data
let newMessage: Message = MessageFactory.createMessageFromData(data)
```





### Adding a New MultiSelect Message

```typescript
let data: MessageData {
        id: 6,
        type: MessageType.multiSelect,
        content: 'question content',
        options: [
          {
            id: 600,
            label: 'option 1'
          },
          {
            id: 601,
            label: 'option 2'
          },
          {
            id: 602,
            label: 'option 3'
          },
          {
            id: 603,
            label: 'option 4'
          }
        ],
        triggers: [
          {
            id: 610,
            expectedResponses: {
              messageId: 6,
              optionIds: [
                605
              ]
            },
            action: {
              type: 'nextQuestion',
              nextQuestionId: 7
            },
            resultReport: '',
          },
          {
            expectedResponses: {
              messageId: 6,
              optionIds: []
            },
            id: 611,
            action: {
              type: 'nextQuestion',
              nextQuestionId: 7
            },
            resultReport: '',
            reply: 'some reply'
          }
        ],
        defaultTriggerId: 611
}

// create new message from data
let newMessage: Message = MessageFactory.createMessageFromData(data)
```



