## Setting up the Web Ui application with IIS
- Open IIS Manager and create a new Web Site with the following settings:
  - Site Name: ChessInfo: 
  - Application Pool: DefaultAppPool
  - Physical Path: [project folder]\WebUI\app 
  - Binding: http, port 80;
  - Host name: localhost
  - In IIS Manager left pane, right-click on the newly created ChessInfo web application and select 'Add Application...'
  - Set the  Alias to 'api' and physical path to [project folder]\ChessIno.Api
  - Make sure both the ChessInfo and api applications use the same application pool (created and set by default). It should be named 'ChessInfo';
  - In IIS Manager, left pane, Application Pools node, make sure Chess info uses the 'ApplicationPoolIdentity' identity

## Setitng up the Database on a local Sql Server instance(**)
- Open Sql Server Management Studio and create a new database 'ChessInfo' with default settings;
- From the application folder, open 'LoginAndUserCreation.sql' in Sql Server Management Studio and execute it;
- Once the script has run successfully, in Sql Management Studio, expand Databases/ChessInfo/Security/Users;
- Right click IIS APPPOOL\ChessInfo -> Properties -> Membership and select db_owner;
 
** For details, or if you are setting up the database on a remote server instead of local, please check this article: https://blogs.msdn.microsoft.com/ericparvin/2015/04/14/how-to-add-the-applicationpoolidentity-to-a-sql-server-login/


