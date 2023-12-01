## Responsive design

Door gebruik te maken van em maatheden, flex en media queries is het component en de container hiervan responsive gemaakt. 

```
section{
        display: flex;
        flex-flow: row wrap;
        padding: 1em;
        width: 100%;
        justify-content: space-between;
        align-items: center;
    }
    #circle{
        width: 2em;
        height: 2em;
        background-color: rgba(13, 158, 255, 0.5);
        display: inline-block;
        border-radius: 50%;
        margin-top: 2.3em
    }

	@media screen and (width < 600px) {
		section {
			width: 20em;
		}
	}
	@media screen and (width < 665px) {
		section {
			width: 25em;
		}
	}
	@media screen and (width < 765px) {
		section {
			max-width: 30em;
		}	
	}
```
## Progressive enhancement

Door de data dynamisch op te halen via een CMS, is er geen JS gebruikt voor het component, dit zorgt ervoor dat het component volledig weergeven wordt zonder JS. Verder is de CSS alleen opmaak en wordt dit gebruikt voor de lijn in het midden, zonder CSS is de data dus nog wel leesbaar maar een stuk minder mooi om naar te kijken.

### Pagina zonder JS

![image](https://github.com/MokhtarAkle/dont-repeat-yourself-component-building-block/assets/45001009/087d2473-1870-4be1-a763-f410d09aeed3)

### Pagina zonder CSS

![image](https://github.com/MokhtarAkle/dont-repeat-yourself-component-building-block/assets/45001009/63baf247-75d4-4781-8b5f-3ebf06531ac2)


## Toegankelijkheid

Door gebruik te maken van semantische HTML elementen waar mogelijk en alt elementen bij foto's heb ik geprobeerd het component zo toegankelijk mogelijk te maken.

```
<p>Risiconiveau: <img src="https://cdn-icons-png.flaticon.com/512/5318/5318148.png" alt="risicoicoon">
```
