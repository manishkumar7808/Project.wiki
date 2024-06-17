*******************************number guessing game********************************************* 

#include <iostream>
#include <cstdlib> // For rand() and srand()
#include <ctime>   // For time()

int main() {
    // Initialize random seed
    srand(static_cast<unsigned int>(time(0)));
    
    // Generate random number between 1 and 100
    int numberToGuess = rand() % 100 + 1;
    int guess = 0;
    int numberOfGuesses = 0;

    std::cout << "Welcome to the Number Guessing Game!" << std::endl;
    std::cout << "I have selected a number between 1 and 100. Try to guess it!" << std::endl;

    // Game loop
    while (guess != numberToGuess) {
        std::cout << "Enter your guess: ";
        std::cin >> guess;
        numberOfGuesses++;

        if (guess > numberToGuess) {
            std::cout << "Too high! Try again." << std::endl;
        } else if (guess < numberToGuess) {
            std::cout << "Too low! Try again." << std::endl;
        } else {
            std::cout << "Congratulations! You guessed the number in " << numberOfGuesses << " tries." << std::endl;
        }
    }

    return 0;
}


//output
Welcome to the Number Guessing Game!
I have selected a number between 1 and 100. Try to guess it!
Enter your guess: 86
Too high! Try again.
Enter your guess: 80
Too high! Try again.
Enter your guess: 70
Too high! Try again.
Enter your guess: 50
Too high! Try again.
Enter your guess: 30
Too high! Try again.
Enter your guess: 10
Too low! Try again.
Enter your guess: 20
Too high! Try again.
Enter your guess: 14
Too low! Try again.
Enter your guess: 12
Too low! Try again.
Enter your guess: 13
Too low! Try again.
Enter your guess: 15
Too low! Try again.
Enter your guess: 16
Congratulations! You guessed the number in 12 tries.
