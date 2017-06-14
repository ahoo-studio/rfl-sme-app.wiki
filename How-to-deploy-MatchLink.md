How to deploy MatchLink

- Deployment server step...
 1 : parse push server

 2 : matchlink-rest api server 
    
    $ cd newSmelink-rest-v2/newSmelink-rest-api
    $ npm run deploy

 3 : business page server

    $ cd newSMELink-webApp/newSmelink-rest-api
    $ pm2 start server.bundle.js --name webapp

 4: Matchlink website

    $ cd public_html/
    $ npm run deploy
    