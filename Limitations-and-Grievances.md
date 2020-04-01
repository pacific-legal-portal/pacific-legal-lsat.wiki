# Limitations
The following limitations resulted from our efforts to contain complexity: 

## Question Groups
We've discussed triggers that point from one question to another given a certain answer, but it's worth mentioning that a single trigger can, in theory, point from many questions to another question. It's reasonable to imagine that sometimes we need the answers to multiple questions in order to figure out what to do next. This is functionality that we decided not to implement since the modules we were provided did not include such dependencies between questions and so it wasn't worth the complexity at the time. 

## Question Types
We only added a few question types, namely, autoplay messages, single select questions, and multi select questions. There are many more question types that can be added, but it wasn't something we needed to prioritize.

## The link sharing feature
After a user completes the survey, they're taken to the results page and have the option to copy a link that they can then share with their peers. This feature, was originally not supposed to be included since it required a server, but by itself did not justify building a server. We decided to build it anyway and so a creative solution had to be implemented. We stored all of the object IDs from a user's survey session in the URL of the results page. The results page decodes the object IDs from the URL, looks up the objects in the survey data structure, and then uses it to populate the results. This will unfortunately fail once the url becomes too long to hold all the necessary IDs. 

## choosing the next question based on more complex logic
Figuring out what the next question is, involves looking through each possible answer the user could have given (a question's list of triggers) and matching one of the triggers to the answer that was actually selected. 

Let the following be a trigger for question 1, which is a multi-select question:

```
trigger1 = {
    expectedResponses: [
        {questionId: 1, optionIds: [1,4,2] },
    ],
    action: {
        type: 'next',
        nextQuestionId: 10
    }

}
```

Suppose the user answers the question with optionIds 1, 4, and 2. It makes sense that this trigger would be chosen. 

Now suppose the user answers the question with just optionId 1. Should this trigger run now?

It depends on whether the logic between the options is "option1 AND option4 AND option2", or if it's "option1 OR option4 OR option2". But it could also be "option 1 AND option 4 OR option 2".

Why stop there? This could get infinitely complex; the logic could be: 

```
AND: [
    OR: [
        AND: [
            4,
            2
        ],
        9
    ],
    OR: [
        4,
        1
    ],
    NOT: 3
]

```

This structure is intentionally complex, but it's not inconceivable that nested logic could be useful, or even just a mixture of ANDs and ORs. The module we've implemented thus far doesn't justify such complexity, but it certainly still counts as a limitation.

# Grievances
It's important to keep in mind that this project, as far as it's come, is an experiment. It's about exploring possibilities and validating a hypothesis and in order to accomplish that, we built rather hastily at times, sacrificing longer term maintainability, for an increase in feature output. Here are some of the biggest issues that still exist:

## Leaky Abstractions
Since we didn't have time to refactor as much as we should have, the context, which keeps track of the users progress through the survey, doesn't encapsulate it's members or it's functionality. There's a lot of functionality that should belong in the context, that can be found in the code associated with the results page. Changes to the context schema are quite disruptive to the results page code, since the results page code knows about (and in some cases, controls) how the context functionality is implemented.

## The CSS
The CSS is quite brittle. Making small changes often leads to completely unexpected results. We should have followed flexbox recommendations more closely. 

## File Organization
We made two folders for react containers and components, but there are components inside the folder for containers. Really, both folders shouuld either be merged together or reorganized. 

## Lack of Tests
We needed to sacrifice how much time we put toward writing tests to keep up with the feature requests. There are arguments for and against doing so, but it will certainly make changing the code more difficult. 

## The link between the object data and the components
Currently, the data is loaded from several components right out of a file called `data.tsx`. The data should either be loaded once from the context, or loaded once from the parent react component and then passed into the other components as props. 

As it is now, it's awkward to add code for a user to choose a module from the landing page now because the logic that determines what module to run is in the chatbot page itself.

`data.tsx` also technically loads it twice every time the `getSurvey()` function is invoked. 