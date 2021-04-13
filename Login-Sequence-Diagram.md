# Login Sequence Diagram

|Login Use-Case: Function Sequence|
|---|
|login(Username, Password)|
|SQLSelect=formatSQLSelect(Username, Password)|
|Record=Database.runQuery(SQLSelect)|
|Global.UserID=Record.UserID
|UserInterface.displayPage("ThankYou.html")|

