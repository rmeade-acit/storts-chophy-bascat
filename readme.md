## Project - Storts, Chophy, Bascat

"I'm thinking of a five-letter word..."

### Overview
**Storts, Chophy, Bascat** is a guessing game where a randomly selected word of a specific length is generated, and the user has a certain number of tries to guess the correct word. Similar to Wordle, the terminal will respond with specific words indicating the level of correctness for each letter. 

This project utilizes program design, file input/output (I/O), and error checking to determine your understanding of creating complete object-oriented programs in Java.

---

### Key Requirements

By the end of this project, your program should allow for the following functionality:

* **Read in a file** containing English words. Using a predetermined value, store words of a certain length into a `List` (e.g., `ArrayList`).
* **Randomly select a word** from the list and use it to process input from the user.
* **Get a word input from the user**, and respond with the following logic for each letter:
    * The word **Storts** is printed if a specific letter in a word is correct, *BUT* in the wrong location.
    * The word **Chophy** is printed if a specific letter in a word is correct, *AND* in the right location.
    * The word **Bascat** is printed if no letters in the word meet either requirement.
* **Ensure the user can only guess words** that are the same length as the target word.
* **Extra Credit:** Ensure the user can only guess valid English words (consider that we are utilizing a project file of English dictionary words).
* **Process the output** correctly and efficiently:
    * Clearly show to the user which letters are marked *Storts*, *Chophy*, and *Bascat*.
    * Clearly show the user how many "tries" they have left.
* **Handle the game over states:**
    * If the user has run out of attempts or correctly guesses the answer, show them the "end state" of the game (Win or Loss).
    * Offer the user the option to play again; exit the program gracefully if they refuse.
* **Allow the user to change the difficulty.** This can be done one of two ways:
    * You can pre-set "levels" by including different chances/word lengths as "easy, medium, hard, etc." and have your user select them.
    * You can have the user modify chances/word length directly, just ensure that each input value is validated.

---

### Submission Guidelines

Please submit your file by pushing all changes to your assigned Git repository. Your project submission should consist of **1** file:

* **`LastNameSCB.java`** - This project file should contain your main class and all of your code for the project. Be sure to include any additional assets (like the word dictionary file) needed to actually run the game. 

Additionally, include the following:
* At least **three screenshots** of terminal output taken from your own testing. Include them in a folder labeled `Screenshots`.