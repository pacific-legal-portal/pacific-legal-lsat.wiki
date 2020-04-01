# Adding a Term to Glossary

A term in glossary page consists of two parts: `name` and `explanation`. And a potential part called `list`, which is to display the text as a list style. 

*Note*: the list feild is only temporary for displaying style. Should be taken away as you find a unified way to represent all text format.



Before you starting adding a new term in code, make sure you've got the content that is needed for it.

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