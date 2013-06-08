```js
var Bot = require('ttapi');

global.bots = []; //keeps track of the bots after creation

//specifies bots to be created
global.login = [
    {
        auth: 'xxxxxxxxxxxxxxxxxxxxxxxxxx',
        userid: 'xxxxxxxxxxxxxxxxxxxxxxxxxx'        
    },
    {           
        auth: 'xxxxxxxxxxxxxxxxxxxxxxxxxx',
        userid: 'xxxxxxxxxxxxxxxxxxxxxxxxxx'
    },
    {   
        auth: 'xxxxxxxxxxxxxxxxxxxxxxxxxx',
        userid: 'xxxxxxxxxxxxxxxxxxxxxxxxxx'
    }
]

//creates new bots
global.logbot = function(auth, userid, roomid)
{
    bots.push(new Bot(auth,userid,roomid));
};

//room to go to
var roomid = '50805b63eb35c1398d000061';
for(var i = 0; i < login.length; i++)
{    
    //creates the bots
    logbot(login[i].auth, login[i].userid, roomid);    
}

//each bot has its own event listener
bots[0].on('ready', function(call)
{
    console.log('bot 1 triggered');
    bots[0].speak('this is bot 1');
    bots[0].pm('this is bot 1', userid);    
});

bots[1].on('ready', function(call)
{
    console.log('bot 2 triggered');
    bots[1].speak('this is bot 2');   
    bots[1].pm('this is bot 2', userid);
});

bots[2].on('ready', function(call)
{
    console.log('bot 3 triggered');
    bots[2].speak('this is bot 3');
    bots[2].pm('this is bot 3', userid);
});
```