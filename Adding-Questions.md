When creating a set, you can add questions in the "data" item. Each question should have a unique name and should be formatted in JSON. This page will guide you on how to create multiple choice and written questions, as well as how to change the options and set a description.

> Please note that if you wish to use a ' character within your set, you must place a backslash before it. Failure to do so may result in an error in your set.

## Multiple Choice Question

To create a multiple choice question, use the following format:

```json
{
  "name": "Question 1",
  "type": "multichoice",
  "correct": ["Correct Answer"],
  "incorrect": ["Incorrect Answer 1", "Incorrect Answer 2"]
}
```

In this example, the question is named "Question 1" and the type is set as "multichoice." The "correct" key is an array containing the correct answer, and the "incorrect" key is an array containing incorrect answer choices. You can add as many incorrect answer choices as needed.

> Multiple-choice questions require at least one correct option but do not require any incorrect options, simply leave the incorrect array empty!

Here's an example of a multiple choice question:

```json
{
  "name": "Who was the first president of the United States?",
  "type": "multichoice",
  "correct": ["George Washington"],
  "incorrect": ["Thomas Jefferson", "Abraham Lincoln", "John F. Kennedy"]
}
```

## Written Question

To create a written question, use the following format:

```json
{
  "name": "Question 2",
  "type": "written",
  "description": "This is a <b>long</b> description.",
  "correct": ["Correct Answer", "Variant of Correct Answer"]
}
```

In this example, the question is named "Question 2" and the type is set as "written." The "description" key is an optional field that allows you to provide additional information about the question. You can use HTML tags to format the description. The "correct" key is an array containing the correct answer and its variants.

Here's an example of a written question:

```json
{
  "name": "What is the capital of France?",
  "type": "written",
  "description": "Hint: It starts with the letter P.",
  "correct": ["Paris", "Pari", "Paree"]
}
```

## Changing Options

You can change the options for a multiple choice question by simply editing the "correct" and "incorrect" keys. You can add or remove answer choices as needed.

```json
{
  "name": "Question 3",
  "type": "multichoice",
  "correct": ["Correct Answer"],
  "incorrect": ["Incorrect Answer 1", "Incorrect Answer 2", "Incorrect Answer 3"]
}
```

## Setting a Description

To set a description for a written question, add the "description" key and provide a description in HTML format.

```json
{
  "name": "Question 4",
  "type": "written",
  "description": "This is a <b>long</b> description.",
  "correct": ["Correct Answer", "Variant of Correct Answer"]
}
```

With these guidelines, you can easily create questions for your set. Remember to make your questions thought-provoking and engaging to encourage associative learning among your students.