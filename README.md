<h1 align="center"> Trivia Quiz </h1>


A simple Python console quiz app that uses the Open Trivia Database API (https://opentdb.com/) to generate fun trivia questions! There is no API key required to play.  


For this quiz template, I generated 10 trivia questions from all categories on easy mode!

<h1></h1>

1. This game pulls trivia questions from the Open Trivia Database.
2. Displays the questions one at a time in the terminal.
3. Tracks your score as you play
4. Uses a simple True/False input system

Here's how I layed out my project:
```
trivia-quiz/
│
├── question_model.py     # Defines the Question class
├── quiz_brain.py         # Handles quiz logic (asking, scoring, etc.)
├── data.py               # Stores or fetches question data
└── main.py               # Runs the game
```  
  
CODE OVERVIEW: 


In `question_model.py`:
```
class Question:

    def __init__(self, q_text, q_answer):
        self.text = q_text
        self.answer = q_answer
```
In `quiz_brain.py`:
```
class QuizBrain:

    def __init__(self, q_list):
        self.question_number = 0
        self.question_list = q_list
        self.score = 0
    def still_has_questions(self):
        return self.question_number < len(self.question_list)


    def next_question(self):
        current_question = self.question_list[self.question_number]
        self.question_number += 1
        user_answer = input(f"Q.{self.question_number}: {current_question.text} (True/False): ")
        self.check_answer(user_answer, current_question.answer)

    def check_answer(self, user_answer, correct_answer):
        if user_answer.lower() == correct_answer.lower():
            self.score += 1
            print("You got it right!")
        else:
            print("That was wrong.")
        print(f"The correct answer was {correct_answer}")
        print(f"Your current score is: {self.score}/{self.question_number}.")
        print("\n")
```
In `main.py`:
```
from data import question_data
from question_model import Question
from quiz_brain import QuizBrain

# list of question objects
question_bank =[]
for question in question_data:
    question_text = question["question"]
    question_answer = question["correct_answer"]
    new_question = Question(question_text, question_answer)
    question_bank.append(new_question)


quiz = QuizBrain(question_bank)

while quiz.still_has_questions():
    quiz.next_question()


print("You've completed the quiz!")
print(f"Your final score was {quiz.score}/ {len(question_bank)}")
```
In `data.py`:
```
question_data = [
    {
        "type": "boolean",
        "difficulty": "easy",
        "category": "Entertainment: Video Games",
        "question": "Faust is a playable character in Guilty Gear Xrd Revelator;.",
        "correct_answer": "True",
        "incorrect_answers": ["False"]
    },

    {   "type": "boolean",
        "difficulty": "easy",
        "category": "Geography",
        "question": "New Haven is the capital city of the state of Connecticut in the United States.",
        "correct_answer": "False",
        "incorrect_answers": ["True"]
     },

    {   "type": "boolean",
        "difficulty": "easy",
        "category": "Animals",
        "question": "The Axolotl is an amphibian that can spend its whole life in a larval state.",
        "correct_answer": "True",
        "incorrect_answers": ["False"]},
     ...
```
This is a test case displaying the user experience from my editor:
```
Q.1: Faust is a playable character in &quot;Guilty Gear Xrd Revelator&quot;. (True/False): True
You got it right!
The correct answer was True
Your current score is: 1/1.


Q.2: New Haven is the capital city of the state of Connecticut in the United States. (True/False): False
You got it right!
The correct answer was False
Your current score is: 2/2.


Q.3: The Axolotl is an amphibian that can spend its whole life in a larval state. (True/False): True
You got it right!
The correct answer was True
Your current score is: 3/3.
```
