import random
#WORD BANK

word_Bank=['rizz','ohio','sigma','lol','skibidi','wassup','bussin','sus','cringe','cap','vibe','yeet','india','france','apple','guava'
    ,'water','book','africa','house','rabbit','dog','cat','avengers','harrypotter','eagle','dolphine'
    ,'superman','shrek','frozen','spiderman','tragic','mystery','galaxy','random','panda','tokyo'
    ,'china','nepal','school','happy','sad','betterdays','forreal','sup']
word=random.choice(word_Bank)

#INTIALIZE THE GUESSED WORD WITH UNDERSCORE
guessedWord=['_']*len(word)

#REVEAL FIRST AND LAST LETTER
guessedWord[0]=word[0]
guessedWord[-1]=word[-1]
attempts=10
guessed_letter=set() #TO TRACK LETTERS ALREADY GUESSED
print("WELCOME TO HANGMAN ;)")

#SHOW CURRENT WORD
while attempts > 0:
  print('\nCurrent word: ' + ' '.join(guessedWord) )

#TAKE INPUT
  guess = input('Guess a letter: ').lower()

  #ONLY ACCEPT ONE LETTER
  if len(guess)!=1:
    print("Please enter only one letter!")
    continue

  #CHECK IF GUESS IS CORRECT
  if guess in guessed_letter:
    print("You already guessed that letter!")
    continue
  guessed_letter.add(guess)
  if guess in word:
     for i in range(len(word)):
        if word[i] == guess:
            guessedWord[i] = guess
            print('Great guess!')
  else:
      attempts -= 1
      print('Wrong guess! Attempts left: ',attempts)
    #CHECK IF WORD IS FULLY GUESSED
  if '_' not in guessedWord:
    print('\nCongratulations!! You guessed the word: ', word)
    break
  #IF LOOP ENDS WITHOUT GUESSING
if  '_' in guessedWord:
  print('\nGame over!! The word was: ',word)
