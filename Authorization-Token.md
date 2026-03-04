As of March 2026, due to changes in the lichess API, Chess Forge must add an authentication token to every Opening Explorer request. The details are described in [this lichess blog post](https://lichess.org/@/thibault/blog/the-opening-explorer-now-requires-authentication/FSWh9Zg3).  

The token is unique for each account so `Chess Forge` needs to obtain it from each user who wants to access the Explorer data.

When `Chess Forge` detects **error 401 - "Authorization Required"** (or if the user selects `View->Lichess Authorization Token` from the main menu), the program will present instructions on how to obtain the token

<img width="397" height="323" alt="image" src="https://github.com/user-attachments/assets/97aae1c3-0cbb-4054-a01f-a4fb07350303" />

Clicking on the link shown in the dialog will open the user PC's default browser and navigate to the page where lichess tokens are created.

<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/0670186a-24a6-462d-ae3e-fad8d639528d" />

Note that the `Token Description` can be changed to any text.

Clicking on the `Create` button at the bottom of the screen will result in the token being generated.

<img width="700" height="340" alt="image" src="https://github.com/user-attachments/assets/34c01c99-0ac5-447e-add7-6b63389762e1" />

Copy it, paste into `Chess Forge's` dialog (shown above) and click `OK`. The `Opening Explorer` and the `Top Games` list will now work correctly.
 