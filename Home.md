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
`show dbs` izlistava sve bazepodataka
`use myDB` pravi novu bazu myDB i prebacuje se na nju
`db` kaze vam u kojoj ste bazi trenutno

primer:
`{`
    `firstName: "John",`
    `lastName: "Doe",`
    `memberships: ["mem1", "mem2"],`
    `address: {`
        `street: "4 main st",`
        `city: "Boston"`
    `}`
    `contacts: [`
        `{`
            `name: "Brad", `
            `relationship: "frien"`
         `}`
    `]`
`}`

kreiranje usera:
`db.createUser({`
`    user:"djole",`
`    pwd: "1234",`
`    roles: ["readWrite", "dbAdmin"]`
`});`

pravljenje kolekcije (to je za mongo kao tabela za SQL):
`db.createCollection('customers');`

lista svih kolekcija iz baze:
`show collections`

dodavanje redova (torki, objekata) u kolekciju:
`db.customers.insert({firstName: "John", lastName: "Doe"});`
// ovde samo pravi id, nema potrebe kao u SQL da se podesava primary key, unique, auto increment itd...

moze i vise odjednom (takodje, ne moraju da imaju ista polja kao u SQL):
`db.customers.insert([{firstName: "Brad", lastName: "Pitt"}, {firstName: "Josh", lastName: "Brolin", roles:"Thanos and Cable"}]);`

izlistava sve redove iz kolekcije:
`db.customers.find();`

lep vizuelni ispis:
`db.customers.find().pretty();`

izmena postojeceg reda:
`db.customers.update({_id: ObjectId("5aead59474117d9859373b0a")}, {firstName: "Bred", lastName: "Pit", roles: "Bendzamin Baton"});`
// moraju da se navedu svi atriuti iako se ne menjaju

`db.customers.update({_id: ObjectId("5aead59474117d9859373b0a")}, {firstName: "Bred", lastName: "Pit", roles: "Bendzamin Baton"}, {upsert: true});` //dodaje ako vec ne postoji

brisanje iz kolekcije:
`db.customers.remove({_id: ObjectId("5aead59474117d9859373b0b")});`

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
