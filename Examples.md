Here are two complete examples of sets that utilize all features of Conceita Learn.

## Example 1: US History Quiz

This set is a US History quiz with 5 multiple-choice questions and 1 written response question. The questions cover various topics such as the American Revolution, the Civil War, and the Reconstruction Era.

```
"name" => "US History",
"shuffle" => "false",
"data" => '{
  "When was the Declaration of Independence adopted?": {
    "type": "multichoice",
    "correct": [
      "July 4, 1776"
    ],
    "incorrect": [
      "June 4, 1776",
      "July 4, 1786",
      "June 4, 1786"
    ]
  },
  "Who was the first President of the United States?": {
    "type": "multichoice",
    "correct": [
      "George Washington"
    ],
    "incorrect": [
      "Thomas Jefferson",
      "John Adams",
      "Abraham Lincoln"
    ]
  },
  "What was the main cause of the Civil War?": {
    "type": "multichoice",
    "correct": [
      "Slavery"
    ],
    "incorrect": [
      "States' rights",
      "Economic differences",
      "Political differences"
    ]
  },
  "Who wrote the Emancipation Proclamation?": {
    "type": "multichoice",
    "correct": [
      "Abraham Lincoln"
    ],
    "incorrect": [
      "Ulysses S. Grant",
      "Robert E. Lee",
      "Jefferson Davis"
    ]
  },
  "What was the Compromise of 1877?": {
    "type": "multichoice",
    "correct": [
      "An agreement to end the Reconstruction Era"
    ],
    "incorrect": [
      "An agreement to free all slaves",
      "An agreement to give women the right to vote",
      "An agreement to annex Hawaii"
    ]
  },
  "What were the goals of the Reconstruction Era?": {
    "type": "written",
    "description": "Please provide a detailed response with at least 3 points.",
    "correct": [
      "To rebuild the Southern states and integrate them back into the Union",
      "To give African Americans citizenship and voting rights",
      "To punish the Confederacy and ensure it did not rise again"
    ]
  }
}'
```

## Example 2: Math Quiz

This set is a math quiz with 3 multiple-choice questions and 2 written response questions. The questions cover various topics such as algebra, geometry, and trigonometry.

```
"name" => "Math Quiz",
"shuffle" => "true",
"data" => '{
  "What is the slope of the line y = 2x + 3?": {
    "type": "multichoice",
    "correct": [
      "2"
    ],
    "incorrect": [
      "-2",
      "3",
      "-3"
    ]
  },
  "What is the area of a triangle with base 5 and height 10?": {
    "type": "multichoice",
    "correct": [
      "25"
    ],
    "incorrect": [
      "15",
      "50",
      "30"
    ]
  },
  "What is the value of sin(45)?": {
    "type": "multichoice",
    "correct": [
      "0.7071"
    ],
    "incorrect": [
      "0.5",
      "0.866",
      "1.0"
    ]
  },
  "Solve for x: 2x + 5 = 15": {
    "type": "written",
    "description": "Please provide your answer as a number.",
    "correct": [
      "5"
    ]
  },
  "What is the Pythagorean theorem?": {
    "type": "written",
    "description": "Please provide a detailed response.",
    "correct": [
      "In a right triangle, the square of the length of the hypotenuse is equal to the sum of the squares of the lengths of the other two sides."
    ]
  }
}'
```