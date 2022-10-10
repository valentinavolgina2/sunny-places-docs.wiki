# Node js architecture
https://habr.com/ru/company/ruvds/blog/321104/
https://www.esparkinfo.com/node-js-architecture.html

## Long polling
https://www.esparkinfo.com/node-js-long-polling.html
https://javascript.info/long-polling

## Server Sent Events
https://javascript.info/server-sent-events

https://www.digitalocean.com/community/tutorials/nodejs-server-sent-events-build-realtime-app

https://www.youtube.com/watch?v=d06PFSHfdzM

https://auth0.com/blog/developing-real-time-web-applications-with-server-sent-events/

## WebSocket
https://javascript.info/websocket

# Javascript
https://dmitripavlutin.com/javascript-classes-complete-guide/#7-classes-and-prototypes

https://gomakethings.com/how-i-structure-my-vanilla-js-projects/

https://gomakethings.com/creating-a-time-and-date-utility-library-with-javascript/

https://betterprogramming.pub/object-oriented-programming-the-trillion-dollar-disaster-92a4b666c7c7

https://everyday.codes/javascript/please-stop-using-classes-in-javascript/

# CSS
https://csslayout.io/

# Full Stack JavaScript
https://masteringjs.io/

# Useful links
## Access localhost from mobile device
https://stackoverflow.com/questions/4779963/how-can-i-access-my-localhost-from-my-android-device

## Developer tools in safari on ios
https://www.dummies.com/web-design-development/how-to-use-developer-tools-in-safari-on-ios/#:~:text=1Tap%20the%20Settings%20icon,to%20activate%20the%20Debug%20Console.

## Using Google Chrome Console On Any Mobile Device
https://dev.to/dev0x0/using-google-chrome-console-on-any-mobile-device-9ec

## Git commands
https://levelup.gitconnected.com/20-git-commands-i-use-nearly-every-day-with-examples-70e6d9c2f1b3

## Auto deploy to Heroku from Github error
https://stackoverflow.com/questions/71892543/heroku-and-github-items-could-not-be-retrieved-internal-server-error

## Mangodb playground
https://mongoplayground.net/

## MongoDB: How to match documents where all array elements match predicate
http://www.askasya.com/post/matchallarrayelements/

## Weather website
https://www.ventusky.com/

https://en.wikipedia.org/wiki/Severe_weather_terminology_(United_States)

## Caching in Nodejs
https://blog.logicwind.com/caching-in-nodejs/

https://developer.redis.com/create/heroku/herokunodejs/

https://www.mixmax.com/engineering/chrome-back-button-cache-no-store


## Load testing
https://devcenter.heroku.com/articles/application-load-testing


## Heroku dynos
https://railsautoscale.com/how-many-dynos/

## Hikes
https://3minutehikes.wordpress.com/the-hikes/

https://help.heroku.com/0K37UK3A/which-dynos-will-my-app-need-and-how-many-of-them


# Caching

## Static files
https://blog.logrocket.com/caching-headers-a-practical-guide-for-frontend-developers/

https://regbrain.com/article/cache-headers-express-js

https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching

https://web.dev/performance-get-started-httpcaching-6/

https://web.dev/i18n/ru/http-cache/

## Redis (server-side caching)
https://www.youtube.com/watch?v=_nFwPTHOMIY

https://www.digitalocean.com/community/tutorials/how-to-implement-caching-in-node-js-using-redis

https://devcenter.heroku.com/articles/connecting-heroku-redis

https://medium.com/the-node-js-collection/simple-server-side-cache-for-express-js-with-node-js-45ff296ca0f0

https://mytrashcode.com/redis-on-heroku


# Workers (Background jobs)

https://devcenter.heroku.com/articles/node-redis-workers

https://devcenter.heroku.com/articles/request-timeout#debugging-request-timeouts

https://www.youtube.com/watch?v=b7DJEAJZsG0

https://codeburst.io/worker-processes-with-heroku-by-example-49863913008f

## Bull

https://optimalbits.github.io/bull/

https://github.com/felixmosh/bull-board

https://github.com/OptimalBits/bull



# Scheduled jobs

https://www.youtube.com/watch?v=StkFajPnd7w


# Notification library

https://jsuites.net/v4/core/javascript-toast

https://github.com/jsuites/jsuites/blob/master/src/notification.js


# Submit form without reloading

`$('#reviewForm').on("submit", function(event) {`
        
        `event.preventDefault();`
        `let rating = $( "#rating" ).val()`
        `let body = $( "#messageBody" ).val()`
        `const data = { review: { rating: rating, body: body } }`
        
        `$.ajax({`
            `url: `/places/${hike._id}/reviews`,`
            `type: 'POST',`
            `dataType: 'json',`
            `data: data,`
            `async: true,`
            `success: function (res) {`
                `console.log( res.rating );`
                `console.log( res.body );`
                `console.log(res.author);`
            `},`
            `error: function ( res ) {`
                `console.log( res.responseText );`
                `console.log( res.status );`
            `}`
        `} );`
        
        
    `});`

`module.exports.validateReview = ( req, res, next ) => {`
    `console.log(req.body)`
    `const { error } = reviewValidSchema.validate(req.body);`
    `if ( error ) {`
        
        `const message = error.details.map( el => el.message ).join( ',' );`
        `console.log( message )`

        `res.writeHead(500, {"Content-Type": "text/plain"});`
        `res.write(message);`
        `res.end();`

    `} else {`
        `next();`
    `}`
`}`

