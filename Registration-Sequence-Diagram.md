# Registration Sequence Diagram

|Register Use-Case: Function Sequence|
|---|
|Register(Email, Username, Password, VerifyPassword)|
|SQLInsert=formatSQLInsert(Email, Username, Password, VerifyPassword)|
|Success=Database.runQuery(SQLInsert)|
|UserInterface.displayPage("ThankYou.html")|

![](https://raw.githubusercontent.com/vandeverj/Recipe-App/main/Vandever-Jacquelyn-Exercise-3.png)