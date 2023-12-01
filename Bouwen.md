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

## Data ophalen Hygraph en weergeven in component

Om de status in te vullen met content uit hygraph moest ik hier eerst een schema voor maken en deze vervolgens invullen met content. Dit was redelijk simpel en makkelijker gemaakt door mijn schetsen waardoor ik al wist welke velden ik nodig had.

![image](https://github.com/MokhtarAkle/dont-repeat-yourself-component-building-block/assets/45001009/affa060d-1479-4f31-ad4d-477e24a5948f)
![image](https://github.com/MokhtarAkle/dont-repeat-yourself-component-building-block/assets/45001009/b03d46b3-6df1-4a97-8a55-63382da26a5b)

Vervolgens moest ik deze data binnenhalen door middel van een query. Na wat rond te spelen in de API playground, realiseerde ik me dat een gq1 element meerdere queries kan ophalen in 1 pagina. Na deze data terug te sturen naar de wens pagina, moest ik een manier vinden om deze data in een component te weergeven. Na uren rond te zoeken en te experimenteren met svelte.store, verschillende routes etc. realiseerde ik me dat ik data kon meegeven bij het callen van een component. Door hier de opgehaalde data van de wens pagina mee te sturen, kon ik in de componenten dynamisch content ophalen.

```
 let query = gql`
    query getWish($id: ID!) {
      wish(where: { id: $id }) {
        id
        heading
        description
        date
        label
        image {
          url
        }
      }
      statusUpdates {
        date
        comment {
          text
        }
        uid
        id
      }
    }
  `;


  const variables = { id };

	const request = await hygraph.request(query, variables);

  return {
  
      wish: request.wish, // Hier halen we de enkele wens op
      statusupdates: request.statusUpdates
  };
}
```

```
		<Status {data} />

```