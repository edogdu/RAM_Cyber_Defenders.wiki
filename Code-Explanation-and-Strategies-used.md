Strategies:

While implementing this game, we work around the [Unity Engine's XR ​Interaction ​Toolkit](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.0/api/UnityEngine.XR.Interaction.Toolkit.html) to provide the basic gameplay for our game. We mainly employing its [Class XRGrabInteractable](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.0/api/UnityEngine.XR.Interaction.Toolkit.XRGrabInteractable.html) and [XR Socket Interactor](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.0/manual/xr-socket-interactor.html). To ensure our game functions properly, we utilize XRGrabInteractable to provide objects with "grab" functionality. We then employ XR Socket Interactor to create sockets on the board, using it to check cards and assign values when triggered.

## XRGrabInteractable: BlueCardGrabInteraction

<strong>This script manages the placement of a "Blue Card" onto a socket, aligning its position and rotation, activating a hidden model upon placement, and interacting with game systems like turns and drawing cards while also adjusting its physics to freeze its position and rotation when placed. BlueCardGrabInteraction also included two other socket and active them when is necessary. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/BlueCardGrabInteraction.png" alt="Blue Card Grab Interaction">
</p>


## XRGrabInteractable: GreenCardGrabInteraction

<strong> Similar to the BlueCardGrabInteraction, this script manages the placement of a 'Green Card' onto a socket, aligning its position and rotation, activating a hidden model upon placement, and interacting with game systems such as turns and drawing cards, while also adjusting its physics to freeze its position and rotation when placed. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/GreenCardGrabInteraction.png" alt="Green Card Grab Interaction">
</p>

## XRGrabInteractable: RedCardGrabInteraction

<strong> Similar to the above Grab Interaction, this script manages the placement of a 'Rec Card' onto a socket. Unlike the previous script, this script will not use any model </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/RedCardGrabInteraction.png" alt="Green Card Grab Interaction">
</p>


## MonoBehaviour: CardAttachListener

<strong> This code listens for when a card is placed in the game environment. When a card is grabbed, it checks its color and logs a message depending on whether it's blue or green. For debugging purpose, an message for debugging will be send out to the console, reproting back what is the socket it attach to. When Object is destory the listener of that object will be destory.  </strong>

## MonoBehaviour: AIPlayer

<strong> This Unity script manages the behavior of an AI player in a card game. It handles tasks like picking up cards, determining where to place them based on color and available sockets, and displaying relevant dialogue. Additionally, it controls the sequence of actions during the AI player's turn and handles card movement between game areas. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/AI%20player.png" alt="AIPlayer">
</p>

## XRGrabInteractable: CardInteraction

<strong> This script allows cards to interact with sockets in a VR environment. When a card enters a socket, it aligns with it, freezes in place, and activates a hidden model associated with it. When the card leaves the socket, it resets its state and hides the model.</strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Card%20Interaction.png" alt="CardInteraction">
</p>

## MonoBehaviour: CardsInformation

<strong> This Unity script defines the properties of cards in the game, including their ownership (Player 1 or Player 2), symbol (representing different card types), and color (Blue, Green, or Red). It initializes these attributes and provides methods to access and compare them. Additionally, it includes functionality to check for the presence of the `GameManager` in the scene. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Card%20Information.png" alt="CardsInformation">
</p>

## MonoBehaviour: ClickingCardLeft

<strong> This script manages the display of the number of cards left in the deck. It updates a TextMeshPro (TMP) text component to show the count by accessing the `ReorderDeckCount` property from the associated `DeckManager` script. If the `DeckManager` is not found in the scene, it logs an error message. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Clicking%20Card%20Left.png" alt="ClickingCardLeft">
</p>

## MonoBehaviour: CorrectingPostion

<strong> This script ensures that cards remain on top of the deck by moving them back if they fall below the table's surface. It checks the card's Y-position against the table's Y-position and, if the card is below the table, moves it to the top of the deck. The script initializes by finding references to the table and deck game objects. If the deck reference is null, it logs an error message. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Correcting%20Postion.png" alt="CorrectingPostion">
</p>

## MonoBehaviour: DeckManager

<strong> This script manages the deck of cards in the game. It shuffles card prefabs to initialize the deck, draws cards from the top, and assigns player ownership based on the current turn. It also triggers the AI player's turn and handles win conditions when the deck is empty. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Deck%20Manager.png" alt="DeckManager">
</p>

## MonoBehaviour: Dialogue

<strong> This script manages dialogue display in the game. It updates a TextMeshProUGUI component with card-related dialogue and activates a textbox to show it. The `Speech` method triggers the dialogue update, and a coroutine controls the duration of the textbox display. There's also commented-out code attempting to manage the textbox's visibility per turn, which may be revisited later. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Dialogue.png" alt="Dialogue">
</p>

## MonoBehaviour: FindAttachedCards

<strong> This script locates all objects tagged as "BlueCard" in the scene and checks if they have an XR grab interactor attached. This is for debugging. If a blue card with a grab interactor is currently selected, it logs a message indicating the card's attachment. </strong>

## MonoBehaviour: FreezeDeck && FreezeObject

<strong> This script allows freezing the position and rotation of a GameObject through boolean variables set in the Unity Editor. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/Freeze%20Deck.png" alt="FreezeDeck">
</p>

## MonoBehaviour: GameManager

<strong> This script controls game flow and scoring. It initializes game objects, manages turns, and determines winners based on occupied blue sockets. It displays scores and relevant UI elements accordingly, activating the board and play-again button while deactivating the pause menu. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/GameManager.png" alt="GameManager">
</p>

## XRSocketInteractor: GreenSocketCardHandler

<strong> 
This script manages interactions with green sockets, including occupancy tracking and filtering objects based on card type. It handles object selection and deselection, updating occupancy status accordingly. Additionally, it adjusts interaction layers based on socket occupancy and attached objects. 
</strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/GreenSocketCardHandler.png" alt="GreenSocketCardHandler">
</p>

## MonoBehaviour: MenuController

<strong> 
This script controls the menu functionality in the game. It includes methods to start the game, return to the main menu, and quit the application. The `StartBtn` method loads a scene named "SecondRerrangement", the `MenuBt` method loads a scene named "MainMenu", and the `QuitBtn` method exits the application.</strong>

## MonoBehaviour: MessageCardLeft && MonoBehaviour: MessageWasted

<strong> 
These scripts handle displaying the number of cards left and wasted in the game. `MessageCardLeft` shows the remaining cards, while `MessageWasted` tracks and displays the wasted cards count. The latter updates continuously in the Update method and includes a method to increment the count. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/MessageCardLeft.png" alt="MessageCardLeft">
</p>

## XRSocketInteractor: RedSocketPlayer2 && RedSocketCardHandler

<strong> 
Two script was programmed similarly.
Two script handles interactions with red sockets, allowing them to accept cards. It manages the occupancy status of the socket, determines the type of card it accepts, and triggers actions when a card is placed. Additionally, it includes logic to destroy cards and trigger animations when a red card is placed in the socket. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/RedSocketCardHandler.png" alt="RedSocketCardHandler">
</p>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/RedSocketPlayer2.png" alt="RedSocketPlayer2">
</p>

## XRSocketInteractor: XRSocketCardHandler

<strong> 
This script handles interactions with XR sockets, enabling them to accept cards. It manages the occupancy status of the socket, determines the type of card it accepts, and triggers actions when a card is placed or removed. Additionally, it activates and deactivates sockets based on card placement. </strong>

<p align="center">
 <img src="https://github.com/edogdu/RAM_Cyber_Defenders/blob/982ddb9fd5ff8af566703fc65f9073bab5b20937/Wiki%20Resource/image/XRSocketCardHandler.png" alt="XRSocketCardHandler">
</p>

## MonoBehaviour: TipsManager

<strong> 
This script manages in-game tips to guide the player on various actions. It handles showing and hiding different tips based on the game state and player actions. Additionally, it includes functionality to disable tips after they have been shown once.</strong>
