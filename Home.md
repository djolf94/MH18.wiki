## VUE

`v-on:click="coordinates($event)" ` 
kada hocemo da prosledimo event u Vue-u kao za native JS


### Modifajeri:
`<p v-on:click.stop="metod()">`
stopiramo propagiranje na gore kroz dom stablo (inace da smo imali jos jedan div oko ovog <p> i u okviru njega bi mogli da uvatimo click event)

`<a href="link" v-on:click.prevent="metod()">`
prevent ce da spreci dalje difolt ponasanje, u ovom sluaju nece otici na link (inace bi prvo odradilo Vue metod pa onda otislo na link)

`<p v-on:click.once="coordinates($event)">`
samo prvi on click ce pozivati metod

ostali: [modifajeri](https://vuejs.org/v2/guide/events.html#Key-Modifiers)
Imamo za hvatanje odredjenog unetog slova, ili ako je page down itd...
`<input type="text" v-on:keyup.space="spacePressed">Sve samo ne space</input>`
`v-on:keyup.space.enter` sa tackom ih cejnujemo, ovo sad poziva metod i kad je space i kad je enter

`v-on:keyup.shift.space` modifajer keys: ctrl, shift, alt         key modifajers: sve ostalo
ovo sad radi samo ako pritisnemo shift i space u isto vreme

## MongoDB

## EXPRESS
pravljenje app
`const express =  require('express'); //vraca f-ju`
`const app = express(); //po konvenciji promenljivu nazivamo app`

listener:
`app.listen(port, () => console.log('Listening on port ' + port));`

vracamo kurs sa trazenim id-jem:
`// /api/courses/1`
`app.get('/api/courses/:id', (req, res) => {`
`    res.send(req.params.id);`
`});`





## NODE

eksportovanje iz modula
`function log(message) {`
  `//send an HTTP request`
  `return message;`
`}`
`module.exports.logovanje = log;`

u drugom modulu onda pozivamo sa:
`const log = require('./logger.js');`
`console.log(log.logovanje('poruka'));`

isparsijamo putanju, ime, ekstenziju iz imena fajla
`const path = require('path');`
`var pathObject = path.parse(__filename);`

slobodna memorija na sistemu
`const os = require('os');`
`var freeMemory = os.freemem();`

sadrzaj fajla
`const fs = require('fs');`
`fs.readdir('./', function(err, files){`
    `if`
        `(err) console.log('Error', err);`
    `else`
        `console.log('Result', files);`
`})`;

Event:

`const EventEmitter = require('events'); //vraca EventEmitter klasu`

`const emitter = new EventEmitter(); //pravimo objekat klase EventEmitter`

`//pravimo listener`
`//umesto on moze i addListener isto je`
`//redosled emitera i listenera je bitan (ne moze prvo emit ofc)`

`emitter.on('messageLogged', function(arg) {`

    `console.log('Listener called', arg);`

`}),`

`setTimeout(function() {`

    `//emitovali smo event`
    `emitter.emit('messageLogged', {id: 1, url: "http://www.google.com"});`

`}, 2000);`

Server:
`const http = require('http');`

`const server = http.createServer((req, res) => {`

    `if (req.url === '/') {`

        `res.write('Hello World');`

        `res.end();`

    `}`

    `if (req.url === '/api/admin') {`

        `res.write(JSON.stringify(['ti', 'si', 'admin']));`

        `res.end();`

    `}`

`});`

`server.on('connection', () => {`

    `console.log('New connection');`

`});`

`server.listen(3000);`

`console.log('Listening on port 3000...');`
