## Custom properties gebruikt

Voor de leertaak "Look and Feel" heb ik een aantal `custom properties` aan kleuren en `border-radius` gegeven.

<img width="260" alt="Schermafbeelding 2022-12-13 om 09 42 26" src="https://user-images.githubusercontent.com/89298385/207268143-55ed63e1-f6b7-4a05-bb90-1bce8001a0b8.png">


[Zie de :root section in de style.css](https://github.com/Stefan-Espant/look-and-feel-corporate-identity/blob/492d3b7d19b8d69c38c42bd8a698e9ac5959adfe/styles/style.css#L1-L22)

```css
:root {

  /* color */
  --c-primary: #B9005F;
  --c-default: #fff;
  --c-light: #fff;
  --c-accent-primary: #eee;
  --c-accent-secundary: #888;
  --c-accent-tetriary: #444;
  --c-invert: #222;
  --c-alert: #E30059;
  --c-warning: #FFD05F;
  --c-succes: #25AE93;
  --c-info: #606eb3;

  /* border */

  --border-radius-min: 0.2em;
  --border-radius-default: 0.4em;
  --border-radius-round: 50%;

}
```



## Een betere structuur hebt toegepast in jouw CSS bestand(en) en dit hebt gedocumenteerd in de wiki van de leertaak

Om aan te tonen dat ik custom properties heb toegepast, staat hieronder een voorbeeld code in css die aantoont hoe de kleur en border-radius over een `custom property` beschikken.

<img width="360" alt="Schermafbeelding 2022-12-13 om 09 45 27" src="https://user-images.githubusercontent.com/89298385/207268761-dc66adf2-0054-4397-9851-a178bf2f5707.png">

[Zie de leertaak "Look and feel"](https://github.com/Stefan-Espant/look-and-feel-corporate-identity/wiki/Index)

## Container queries of media queries op basis van styles hebt gebruikt

Naast de `media queries` voor de schaalbaarheid heb ik ook een `media query` toegepast voor een donkere modus. 
Die ziet er in de code alsvolgt eruit:

<img width="260" alt="Schermafbeelding 2022-12-13 om 09 43 57" src="https://user-images.githubusercontent.com/89298385/207268434-9c6efda2-022d-4ea2-a622-92f766d5ad9a.png">

