`v-on:click="coordinates($event)" ` 
kada hocemo da prosledimo event u Vue-u kao za native JS


### Modifajeri:
`<p v-on:click.stop="metod()">`
stopiramo propagiranje na gore kroz dom stablo (inace da smo imali jos jedan div oko ovog <p> i u okviru njega bi mogli da uvatimo click event)

`<a href="link" v-on:click.prevent="metod()">`
prevent ce da spreci difolt dalje difolt ponasanje, u ovom sluaju nece otici na link (inace bi prvo odradilo Vue metod pa onda otislo na link)

`<p v-on:click.once="coordinates($event)">`
samo prvi on click ce pozivati metod

ostali: [modifajeri](https://vuejs.org/v2/guide/events.html#Key-Modifiers)
Imamo za hvatanje odredjenog unetog slova, ili ako je page down itd...
