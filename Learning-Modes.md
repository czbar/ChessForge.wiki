The application can be in one of the following **Learning Modes**:
* IDLE
* MANUAL REVIEW
* TRAINING
* GAME

![image](https://user-images.githubusercontent.com/7270924/188308290-5b01ff51-9194-413a-b621-54c6896fac6c.png)

## IDLE

Upon starting, the application enters the **IDLE** mode. It transitions to the **MANUAL_REVIEW** once a Workbook has been read in.

The IDLE mode is returned to when the Workbook is closed.

## MANUAL REVIEW  

In this mode, the user can browse the Workbook, request evaluations of moves and lines and edit the Workbook e.g. by adding their own moves.

The user can choose to start a training session, thus transitioning to the **TRAINING** mode, or start a game against the engine, thus transitioning to the **GAME** mode.

## TRAINING

The user enters the **TRAINING** mode from the **MANUAL REVIEW** after choosing the position to start a training session from. The **TRAINING** mode can also be returned to from a **GAME** that was started during the training session.

In the **TRAINING** mode, the user is tested against the content of the Workbook. The program checks user's moves against the Workbook and advises the user accordingly. Once the user makes a move that is not in the Workbook, the program activates the engine and starts a **GAME**.  At any point the user can roll back the training to an earlier move within the session or return to the **MANUAL REVIEW**.

## GAME

In this mode the user plays a game against the engine. The game could have been entered from the **MANUAL REVIEW** or from **TRAINING**. Depending on which mode the **GAME** was entered from, the GUI will look different and certain operations (e.g. evaluations) may be permitted or not but the engine operates in the same way. 
