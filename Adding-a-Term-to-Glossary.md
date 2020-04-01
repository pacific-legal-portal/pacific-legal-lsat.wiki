# Adding a Term to Glossary

A term in the glossary page consists of two parts: `name` and `explanation`. There is also a potential part called `list`, which is to display the text as a list style. 

*Note*: the list field is only a temporary approach for displaying style. This should be changed when you find a unified way to represent the text format.



Before you add a new term in code, make sure you've have all the required content.

Now, open the file `glossaryContent.tsx`, and add an object to the end of the array.

```typescript
[
  ....,
  // new term
  {
    name: "the name of the term",
    explanation: "the explanation of the term"
  }
]
```



And that's all you have to do to add a new term!