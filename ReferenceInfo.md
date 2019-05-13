This script is attached to GO GameReference.   
It is a MonoSingleton. There will only be one of them called within the game. 

It creates a reference list of Gameobjects, buttons, and main scenes to be rendered into each main scene.  

Each item in the game has a script on it depending on what category it falls into. 

BigPage - this is reference to our "scenes"  
* MainMenu 
* OpeningRitual
* Setting 

MenuPage - this is reference to the options available on the Main Dial page. (can we come up with a clearer name for this)  
* TextingPage 
* DialPage
* PhoneCallPage 
* PhoneAnsweredPage (DOE) 
* FinalRitualPage (currently Empty) 

ToSpecifiedPage - reference of buttons and pages the buttons should take you. (Page Trans Button Item) 

SceneDic - This was initially for when we where working with in separate scenes. However, right now it is still attached to the the script GameStates. 

CameraRenderItem - These are objects that need to be rendered via the camera, this is not including objects under UI. This was created to help with problems rendering Particles and the Pointer over top of UI.
* Particles of Texting
* Pointer of Planchette  