Dit is de laatste sprint week die we hebben, bestaande uit 3 dagen. Tijdens deze week hebben we er volop voor gezorgd 1 pagina tot de detail uit te werken om de tevredenheid van onze opdrachtgevers vast te stellen.

## Week 5
* Eindgesprek 1
* Gespeeld met V-model
* Responsiveness van elementen bijgewerkt
* HeaderPaginaComp
* Summary / bulletpoint Comp 
* Eindgesprek 2

## Eindgesprek 1
Wij hebben een eindgesprek gehad dinsdag ochtend om te kijken hoe de tevredenheid van onze opdrachtgevers ervoor ligt. Hierbij kwam eruit dat ze nog niet tevreden waren omdat het resultaat voor hun oog nog te vercweg lag. Daarom hebben we besloten sowieso 1 pagina tot de puntjes af te maken om dit te laten kunnen zien. <br><br>

[Link naar het gesprek](https://www.notion.so/sha-na/21-06-2022-eind-gesprek-dc40e3f0c0964a9db80ea6a4200c80ab)


## Gespeeld met V-model 
Ik heb om Vue beter onder de knie te krijgen wezen kijken naar V-model. Deze heb ik geïnplementeerd in mijn quotecomp.vue om mijn javascript code te verminderen. Hierbij heb ik V-model gezet op mijn input samen met een eventlistener op input change. Deze verwijze naar de method die de kleur defineerd.

```
<script>
export default {
  name: 'QuoteComp',
  data() {
    return {
      colorCode: '',
    }
  },
  methods: {
    changeColor() {
      const bubble = document.querySelector('.bubble')
      bubble.style.backgroundColor = this.colorCode
      bubble.style.setProperty('--border-color', this.colorCode)
    },
  },
}
```

```
 <input
            type="color"
            id="colorWeel"
            value="#f8f0d5"
            v-model="colorCode"
            @input="changeColor"
          />
          <label for="colorWeel"
            ><img
              src="https://images.prismic.io/cmd-midterm/5aa4c117-b663-4f09-9144-1c33b6798026_colorpicker.png?auto=compress,format"
          /></label>
```

## Responsiveness van elementen bijgewerkt
Ook heb ik de responsiveness bijgewerkt door middel van fonts in VW of EM, Display:Flex / Wrap en media 
* HeaderPaginaComp
* Summary / bulletpoint Comp 
