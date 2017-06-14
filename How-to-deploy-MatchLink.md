### Deployment server step...

 1 : Parse push server

    $ cd parse-server-smelink/
    $ pm2 start index.js --name parse 

 2 : Matchlink-rest-api server 
    
    $ cd newSmelink-rest-v2/newSmelink-rest-api
    $ npm run deploy

 3 : Business page server

    $ cd newSMELink-webApp
    $ pm2 start server.bundle.js --name webapp

 4: Matchlink website

    $ cd public_html/
    $ npm run deploy
 
 5: Matchlink-chat-api server

    $ cd smelink-chat-webapp/smelink-chat-webserver/
    $ npm run deploy
    
 6: Cache server

    $ docker start some-redis

### Lists server 

    $ pm2 ls

### Monitors

    $ pm2 monit

### Restart app

    $ pm2 restart <process-id>