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

