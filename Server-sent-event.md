When weather data gets staled, notify client that they need to refresh the page

Client code:

```
   if (typeof(EventSource) == 'undefined') {
        Alert('Error: Server-Sent Events are not supported in your browser');
        return;
    }
    
    const eventUrl = location.origin + "/events"
   
    const evtSource = new EventSource( eventUrl );

    evtSource.onopen = function() {
        //console.log('SSE onopen')
    }

    evtSource.onmessage = function ( event ) {
      //  console.log(event.data)
        if ( event.data == 'weather updates' ) { 
            document.getElementById( 'refreshMessage' ).classList.remove( 'hidden-row' )
            document.getElementById( 'refresh' ).classList.remove( 'hidden-row' )
        }
    }

    evtSource.onerror = function(event) {
        // console.log( 'SSE error ' + event )
        // document.getElementById( 'refreshMessage' ).classList.remove( 'hidden-row' )
        // document.getElementById( 'refresh' ).classList.remove( 'hidden-row' )
    }

    document.getElementById( 'refreshBtn' ).addEventListener( 'click', () => { 
        document.getElementById("filterForm")?.submit();
    })
```

Server code

```
module.exports.subscribe = async ( req, res, next ) => {

    try {
        const headers = {
            'Content-Type': 'text/event-stream',
            'Connection': 'keep-alive',
            'Cache-Control': 'no-cache'
        };
        
        res.set({
            'Content-Type': 'text/event-stream',
            'Connection': 'keep-alive',
            'Cache-Control': 'no-cache'
        } )
    
        //const ip = (req.headers['x-forwarded-for'] || '').split(',').pop().trim() || req.socket.remoteAddress
        
        res.writeHead(200,headers);
        
        const clientId = Date.now();
    
        const subscriber = new Subscriber( { clientId : clientId, updates: false });
        await subscriber.save();
    
        setTimeout(async function sendHeartbeat() {
            
            const sub = await Subscriber.findOne( { clientId: clientId } );
            if ( sub != null ) {
    
                res.write(`data: heartbeat\n\n`);
                    
                setTimeout( sendHeartbeat, 50000 ); // 50sec - because Heroku needs to sync with the client every 55 sec
                
            }
        
        }, 1000);
    
        setTimeout(async function checkForUpdates() {
            
            const sub = await Subscriber.findOne( { clientId: clientId } );
            if ( sub != null ) {
    
                if ( sub.updates ) {
                    sub.updates = false;
                    await sub.save();
    
                    res.write(`data: weather updates\n\n`);
                }
                    
                setTimeout( checkForUpdates, 1000 * 60 ); // 2000 = 2sec
                
            }
        
        }, 2000);
        
        req.on('close', async () => {
            console.log( `${clientId} Connection closed` );
            await Subscriber.findOneAndRemove( { clientId: clientId })
        } );
    
    } catch ( e ) {
        e.printStackTrace();
    }
    
}
```