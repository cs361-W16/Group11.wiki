User    

(**Shotaro**)  
As a user, I want to deal cards button, so I can continue playing the game.  
Conversation:  
- It will deal 4 new cards for the user to play.  
- Button is in the same place each turn of the game.   
- Once clicked, it refreshes the page after the change has taken place.    
   
Confirmation:    
- Check that it puts 4 cards on an empty page.    
- Check that it puts 4 new cards down when the table is partially filled.   
		
(**William**)   
As a user, I want a remove card button, so I can beat the game.   
Conversation:    
- Removes card at specified column.    
- Button is in the same place each turn of the game.    
- Once clicked, it refreshes the page after the change has taken place.    
   
Confirmation:    
- Check that it removes the card that is on top of the specific column.    
- Check that it shows an error when trying to remove a card that is not there.    
- Check that it shows an error if the user does not specify a column.    
		
(**Jaydeep**)   
As a user, I want a move card button, so I can add some strategy to the game.    
Conversation:    
- Move a card from one column to another.    
- It will need two text boxes for user input.    
- Button is in the same place each turn of the game.     
- Once clicked, it refreshes the page after the change has taken place.    
    
Confirmation:   
- Check that it moves the card from one column to the other.    
- Check that the user inputted correct inputs.     
- Check that the user filled in both text boxes.    
- Check the source column to see if it has any cards.

Developer    

(**Daniel**)   
As a developer, I want to remember the number of cards drawn, so we can track the game state(end or not).   
Conversation:    
- Stateless.    
- Will play all 52 cards in a single game.  
   
Confirmation:    
- Check to see if number of cards left is 52 at start of the game.
- Check to see if number of cards left is 48 after one deal.
- Check to see if number of cards left is 0 after 13 deals. (End game)
- Check to see if removing cards from an empty deck would cause error.

(**Unassigned**)   
As a developer, I want the deck to be shuffled, so players won’t play the same game twice (player won’t leave game)

Conversation:
- The deck should be shuffled every new game.
- Initialize different game every time.

Confirmation:
- Draw first card from deck and save it, shuffle, draw first card from deck and compare
- Start game and deal, record the first four cards. Start another new game and deal, compare the cards

(**Unassigned**)   
As a developer, I want to remember what cards have been drawn, so the user can play.   
Conversation:    
- Stateless.     
- Will play all 52 cards once in a single game.    
   
Confirmation:    
- Check to see if every card has been dealt in a single game.    
- Check to see if removing cards has any effect on the cards that will be drawn.