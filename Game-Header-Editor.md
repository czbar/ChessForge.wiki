The Game Header Editor allows you to edit the Model Game's or Exercise's header.

![image](https://user-images.githubusercontent.com/7270924/196890199-19d42936-d6d9-4718-92bb-0db1d7107c6d.png)

The `White`, `Black` and `Event` properties take any strings while `Round` must be an integer number.

The `Date` field requires a PGN style format `yyyy.mm.dd`, for example `2022.10.08`. If you only know the year, enter question marks for the month and day value e.g. `2022.??.??`.  If you know the year and month you can enter `2022.10.??`.

To some degree, Chess Forge will try to interpret values entered not exactly in the above format e.g. `2022` will be interpreted as `2022.??.??`. And you don't need to insert `0` in front of single digit month or day. Chess Forge will do it for you.

Also, you can use `/` or `-` as separators. Chess Forge will replace them with dots. 

As an example, if you enter `2022-7/1`, it will be converted to `2022-07-01`. 