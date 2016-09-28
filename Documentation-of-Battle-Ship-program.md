# Documentation of the Battle Ship program

To all team members: Please insert all the documentation in this wiki. Thank you
 

## Functional issues of the BattleShip program
* On the screen to select the position of various ships, the ship will NOT be positioned accurately on the area clicked by the mouse. Instead, it is randomly position on the board. It will cause an error messages such as "There is already a ship at [2,2]" (the current position).
* Also on the same screen, the two buttons to adjust the position of the ships (be it horizontal or vertical) does not work quite well. The ship will positioned as horizontal on default, and can only be position vertically when the down key is pressed. This is a major functional error as the button should work when clicked, not with the down key as there are no instruction to this step and will confuse a lot of players.
* Sometimes, when the play button is clicked and all ships are already placed properly on the board, there might be an error saying "Ships can't fit on the board" while removing one of the ships on the board. 
* When the game is won, there is a field required to key in the player's name in 3 letters. The issue is that there is only a displaying field available for 2 letters, omitting the first.
* After quitting the game and starting it up again for the second time, the program no longer stores the high score from the previous gameplay. Instead, it shows a list of default values.
* Every time the game is started, it will be unable to locate the sound effect file named "ren.wav".
* When the game is lost, it will show a "You lose" message. The functional issue is sometimes it does not show the message when the game is lost, redirecting the player immediately to the home page.

##List of file not being used or not needed 
*  bin
*  tmp
*  out.txt
*  contributors.txt

## Code Documentation
After investigation of the code,most of the coding has been implemented. It is also working and be run without problem.
It is just there several functional issues in the game that need to be fix. The list of functional issues are being listed above and might need to make some changes of the coding to fix it.  

## Things need to be done after being converted
After converting VB to C#, we need to run the program and make sure it runs correctly. If it is not, check for any miss-converted codes and correct it. There may still be bugs in codes. Thus it is important to double check after the convertion.

##Codes that need to fixed

FROM DeplymentController.vb

        If HumanPlayer.ReadyToDeploy Then
            SwinGame.DrawBitmap(GameImage("PlayButton"), PLAY_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)
            'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)
        End If
    
     If sn = _selectedShip Then
                    SwinGame.DrawBitmap(GameImage("SelectedShip"), SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT)
                    '    SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                    'Else
                    '    SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                End If

                'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)

            End If


    If HumanPlayer.ReadyToDeploy Then
            SwinGame.DrawBitmap(GameImage("PlayButton"), PLAY_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)
            'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)
        End If


FROM UtilityFunctions.vb


         Private Sub DrawCustomField(ByVal grid As ISeaGrid, ByVal thePlayer As Player, ByVal small As Boolean, ByVal        showShips As Boolean, ByVal left As Integer, ByVal top As Integer, ByVal width As Integer, ByVal height As Integer, ByVal cellWidth As Integer, ByVal cellHeight As Integer, ByVal cellGap As Integer)
        'SwinGame.FillRectangle(Color.Blue, left, top, width, height)

        Dim rowTop As Integer
        Dim colLeft As Integer




        Select Case grid.Item(row, col)
                    Case TileView.Ship
                        draw = False
                        'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP
                    Case TileView.Miss



(The codes above that may need to be fixed is mark with the ' comment tag)