# Response Matcher

The detailed data design of interface and classes for response matching.  



## ResponseMatcher

Interface of the response matcher.

<br/>

### Methods

```typescript
matchOptions(expectedResponse: ResponseItem, responsePath: ResponsePath): boolean;
```



#### Description

Abstract method to match the condition (expectedResponses) of a trigger with the selected options if one exists.



<br/>

<br/>

## MatchFullResponse

Class implements ResponseMatcher. It requires the condition of a trigger and the selected options of the current question fullly match with each other.

### Methods

```typescript
matchOptions(expectedResponse: ResponseItem, responsePath: ResponsePath): boolean;
```



#### Description

The method matchOptions tells whether the condition of a trigger fully matches with the selected options.



#### Parameters

**expectedResponse**: the condition of a trigger.

**responsePath**: the path the user go trough the survey. It records selected options of questions the user has token.



#### Return Value

A boolean value. If the expectedResponse fully matches with the selected options of the current question recorded in the responsePath, return `true`; Otherwise return `false`.

***Note***: The current questions refers to the question that the trigger with given expectedResponse belongs to.



<br/>

<br/>

## MatchPartialResponse

Class implements ResponseMatcher. It requires the selected options of the current question matches part of the condition of a trigger.



### Methods

```typescript
matchOptions(expectedResponse: ResponseItem, responsePath: ResponsePath): boolean
```



#### Description

The method matchOptions tells whether the selected options partially matches with the condition of a trigger .



#### Parameters

**expectedResponse**: the condition of a trigger.

**responsePath**: the path the user go trough the survey. It records selected options of questions the user has token.



#### Return Value

A boolean value. If the selected options of the current question match parts of the given expectedResponse, return `true`; Otherwise return `false`.

***Note***: The current questions refers to the question that the trigger with given expectedResponse belongs to.