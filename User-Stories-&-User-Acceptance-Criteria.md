# User Stories

- As a person with food allergies, I want to receive menu recommendations that account for my allergies, so that I can choose meals safely.
- As a single-person household, I want to quickly decide what food to order in 배달의민족 for my dinner alone, so that I don’t have to waste my time deliberating over the menu.
- As a university student, I want the app to consider my recent choices and current situation, so that I can receive recommendations that better match what I feel like eating today.
- As a SNU student eating with my club members, I want the app to exclude menus that any member cannot eat (e.g., allergies, dietary restrictions), so that the final pick works for everyone in the group.  

# User Acceptance Criteria

- Given 승호 has opened Metchu! and doesn't know what to eat for dinner alone,
When he answers 3-7 adaptive questions (e.g., "Something spicy?"), 
Then the app narrows down the candidate foods and returns one specific food recommendation that 승호 likes before he runs out of patience.
- Given a user has entered their food allergies in their profile,
When the user requests menu recommendations,
Then the system displays only menus that do not contain the specified allergens.
- Given the user’s recent meal choices and current context, such as time and weather, are available,
When the user starts a new recommendation session,
Then the system uses this information to adjust the food recommendations to better and faster match the user’s current preference.
- Given a group session where one member has a peanut allergy and another is vegetarian, 
When the app generates the final recommendation, 
Then the recommended menu contains no peanuts and no meat. 
