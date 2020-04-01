The following are a few answers to common questions about survey mechanics that might arise:

### How is 'the next question' chosen after the user submits an answer?
Let trigger1 and trigger2 belong to the same question.

```
trigger1 = {
    expectedResponses: [
        {questionId: 1, optionIds: [1,4,2] },
    ],
    todo: "make a privacy policy",
    reply: "not good"
    resultReport: "some paragraph about privacy policies" 
    action: { type: 'next', nextQuestionId: 10 }

}

trigger2 = {
    expectedResponses: [
        {questionId: 1, optionIds: [8,2] },
    ],
    reply: "great"
    action: { type: 'next', nextQuestionId: 5 }
}
```
Suppose the question is a *multi-select* question and the user selects optionIds 1, 4, and 2. 
How does the survey figure out what the next question is? What does it do afterward? Here are the steps it takes:

1. look through each trigger's expectedResponses
2. check that all of optionIds 1, 4, and 2 exist
3. If they all exist: 
* add the reply to the chat. 
* add the result report to the context
* use the action to determine which question to go to, which submodule/module to continue to, or whether to exit the survey.

Following these steps, the trigger that would run is trigger1.

Now suppose the question is a *single-select* question and the user selects option 4. What changes?
For single-select, only step 2 changes. The survey only checks that *one* of the selected options exist in the user's answer.

Following these steps, trigger1 would still run.

Notice that the multi-select question assumes an AND between each optionId - "This trigger will run if the user chooses "option1 AND option4, AND option2". 
In contrast, notice that the single-select question assumes an OR between each optionId - "This trigger will run if the user chooses "option1 OR option4, OR option2"

### What happens when none of the triggers match the user's selected response?
Each question has a default trigger that runs in such a case.

### How does the application know when the survey is over? 
Major control flow is determined by the action object inside the trigger. There are three possibilities: "exit", "start a new module", and "next question"

### How are the modules structured? 
Modules contain submodules, which contain questions.  

### How does the application keep track of a user's progress through a survey?
We keep a global object, called Context, using reacts context API to store the user's progress through the survey. Every time the user answers a question, the application adds the following Result to the context:
1.  questionId - which question was answered?
2.  optionIds - which options were selected to answer this question?
3.  resultReport - what result was associated with this answer?
4.  triggerId: - which of the triggers did the user's answer selection activate?

Each Result is added to a ModuleResult in the context to associate the user's path through a module to the module itself. Since the user's exact path through the survey is captured, it's possible to implement a feature allowing the user to go back and change their answer to a question (provided that the following answers are erased if need be). 

```
fig5
Context: {
    ModuleResults:[
        moduleName:
        Results: [

        ]
    ]
}
```

The context is used to provide access to data that needs to be shared across the application. The ChatBotPage component, adds to the context as questions are answered, and the ResultsPage component reads from it to layout the user's results.

