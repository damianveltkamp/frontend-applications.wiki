In de eerste beoordeling werd mij verteld dat ik niet ver genoeg was met het vertonen van de data, ik had tijdens de eerste beoordeling alleen nog een leaflet kaart met om bali heen een polygon feature getekend met een popup die na het klikken aan de hand van routing een overview liet zien. Echter werd de overview niet goed getoond en kwam de data niet naar voren. Het was dus niet duidelijk of je nog kon uitbreiden wanneer je een extra feature zou uploaden in het json bestand om extra polygonen te tekenen.

Ik heb nu 3 landen toegevoegd aan de kaart die wanneer er op geklikt wordt een popup weergeven die verteld welk land het is waar de gebruiker op geklikt heeft en met de vraag of zij de foto's willen zien die verzameld zijn in dat land.

Wanneer de gebruiker klikt op bekijk collectie wordt aan de hand van routing een sectie weergegeven in het beeld van de gebruiker die de foto's van dat land weergeven in een slider.

## Slider functie
```javascript
const responsiveSlider = () => {
  const slider = document.getElementById('overview--carousel');
  if (slider) {
    let sliderWidth = slider.offsetWidth;
    const slideList = document.getElementById('overview--carousel--items');
    let count = 1;
    const items = slideList.querySelectorAll('div');
    const prev = document.getElementById('prev');
    const next = document.getElementById('next');
    const carouselControl = document.getElementById('item-amount');
    items.forEach((item, index) => {
      const node = document.createElement('li');
      const text = document.createTextNode((index + 1).toString());
      node.setAttribute('data-item', index.toString())
      node.appendChild(text);
      carouselControl.appendChild(node);
    });
    const listnodes = carouselControl.querySelectorAll('li');
    window.addEventListener('resize', () => {
      sliderWidth = slider.offsetWidth;
    });

    const prevSlide = () => {
      if (count > 1) {
        count = count - 2;
        slideList.style.left = '-' + count * sliderWidth + 'px';
        count++;
        listnodes[(count - 1)].classList.add('current');
      } else if (count === 1) {
        count = items.length - 1;
        slideList.style.left = '-' + count * sliderWidth + 'px';
        count++;
        listnodes[(count - 1)].classList.add('current');
      }
    };
    const nextSlide = () => {
      if (count < items.length) {
        slideList.style.left = '-' + count * sliderWidth + 'px';
        count++;
        listnodes[(count - 1)].classList.add('current');
      } else if (count === items.length) {
        slideList.style.left = '0px'
        count = 1;
        listnodes[(count - 1)].classList.add('current');
      }
    };
    const jumpSlide = (node) => {
      slideList.style.left = '-' + node.dataset.item * sliderWidth + 'px';
      count = node.dataset.item;
      node.classList.add('current');
    };
    const clearNodes = (nodes) => {
      nodes.forEach((node) => {
        node.classList.remove('current');
      });
    };
    next.addEventListener('click', () => {
      clearNodes(listnodes)
      nextSlide();
    });
    prev.addEventListener('click', () => {
      clearNodes(listnodes)
      prevSlide();
    });
    listnodes.forEach((node) => {
      node.addEventListener('click', () => {
        clearNodes(listnodes)
        jumpSlide(node);
      });
    });
  }
};
```
## Overview html component
Het overview html component wordt aan de hand van de de *ngFor functionaliteit gevuld met data. ngFor gaat voor elk data punt in output een overview--carousel--item div aanmaken met daarin de item.imageurl.value om de afbeelding te laten zien en de title item.title.value
```html
<div class="overview overview--overlay">
    <div class="overview--close">
        <a href=""></a>
    </div>
    <div id= "overview--carousel" class="overview--carousel">
        <div id="overview--carousel--items" class="overview--carousel--items">
            <div class="overview--carousel--item" *ngFor="let item of output">
                <h2>{{item.title.value}}</h2>
                <img src="{{item.imageurl.value}}">
            </div>
        </div>
        <div class="overview--carousel--controlers">
          <ul id="prev"><li>prev</li></ul>
          <ul id="item-amount">
          </ul>
          <ul id="next"><li>next</li></ul>
        </div>
    </div>
</div>
```

## Juiste data ophalen
Om de juiste data op te halen gebruik ik een splitRouterString functie die uit de url de string split op nation= en alleen de value terug geeft. Deze gebruik ik vervolgens in de getApiUrl in een switch om te bepalen welke url ik moet aanspreken om de juiste data op te halen.
```javascript
    splitRouterString() {
        let split_router_url = this.router.url.split('nation=');
        let nation = split_router_url[1];
        return nation;
    }
    getApiUrl(route) {
        // Switch om te kijken welke data opgehaald moet worden
        switch(route) {
            case 'bali':
                this.api_url = 'https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-26/sparql?default-graph-uri=&query=%23%2B+summary%3A+Get+all+photo%27s+from+%22Indonesia%22.%0D%0A%23%2B+endpoint%3A+https%3A%2F%2Fapi.data.netwerkdigitaalerfgoed.nl%2Fdatasets%2Fivo%2FNMVW%2Fservices%2FNMVW%2Fsparql%0D%0A%0D%0APREFIX+dc%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0D%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fcho+%3Ftitle+%3FplaceName+%3Ftype+%3Fimageurl+WHERE+%7B%0D%0A+++%09%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster20868%3E+skos%3Anarrower*+%3Fplace+.%0D%0A+++%09%3Fplace+skos%3AprefLabel+%3FplaceName+.%0D%0A%0D%0A%09VALUES+%3Ftype+%7B+%22Foto%22+%22foto%22+%22Negatief%22+%22negatief%22+%22Glasnegatief%22+%22glasnegatief%22+%22Dia%22+%22dia%22+%22Kleurendia%22+%22kleurendia%22+%22Lichtbeeld%22+%22lichtbeeld%22%7D%0D%0A%0D%0A+++%09%3Fcho+dct%3Aspatial+%3Fplace+%3B%0D%0A++++++++dc%3Atype+%3Ftype+%3B%0D%0A++++++++dc%3Atitle+%3Ftitle+%3B%0D%0A++foaf%3Adepiction+%3Fimageurl+.%0D%0A+++%09FILTER+langMatches%28lang%28%3Ftitle%29%2C+%22ned%22%29%0D%0A%0D%0A%7D+LIMIT+10&format=application%2Fsparql-results%2Bjson&timeout=0&debug=on'
                break;
          case 'lombok':
            this.api_url = 'https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-26/sparql?default-graph-uri=&query=%23%2B+summary%3A+Get+all+photo%27s+from+%22Indonesia%22.%0D%0A%23%2B+endpoint%3A+https%3A%2F%2Fapi.data.netwerkdigitaalerfgoed.nl%2Fdatasets%2Fivo%2FNMVW%2Fservices%2FNMVW%2Fsparql%0D%0A%0D%0APREFIX+dc%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0D%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fcho+%3Ftitle+%3FplaceName+%3Ftype+%3Fimageurl+WHERE+%7B%0D%0A+++%09%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster7358%3E+skos%3Anarrower*+%3Fplace+.%0D%0A+++%09%3Fplace+skos%3AprefLabel+%3FplaceName+.%0D%0A%0D%0A%09VALUES+%3Ftype+%7B+%22Foto%22+%22foto%22+%22Negatief%22+%22negatief%22+%22Glasnegatief%22+%22glasnegatief%22+%22Dia%22+%22dia%22+%22Kleurendia%22+%22kleurendia%22+%22Lichtbeeld%22+%22lichtbeeld%22%7D%0D%0A%0D%0A+++%09%3Fcho+dct%3Aspatial+%3Fplace+%3B%0D%0A++++++++dc%3Atype+%3Ftype+%3B%0D%0A++++++++dc%3Atitle+%3Ftitle+%3B%0D%0A++foaf%3Adepiction+%3Fimageurl+.%0D%0A+++%09FILTER+langMatches%28lang%28%3Ftitle%29%2C+%22ned%22%29%0D%0A%0D%0A%7D+LIMIT+10&format=application%2Fsparql-results%2Bjson&timeout=0&debug=on'
            break;
          case 'sumbawa':
            this.api_url = 'https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-26/sparql?default-graph-uri=&query=%23%2B+summary%3A+Get+all+photo%27s+from+%22Indonesia%22.%0D%0A%23%2B+endpoint%3A+https%3A%2F%2Fapi.data.netwerkdigitaalerfgoed.nl%2Fdatasets%2Fivo%2FNMVW%2Fservices%2FNMVW%2Fsparql%0D%0A%0D%0APREFIX+dc%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0D%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fcho+%3Ftitle+%3FplaceName+%3Ftype+%3Fimageurl+WHERE+%7B%0D%0A+++%09%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster7367%3E+skos%3Anarrower*+%3Fplace+.%0D%0A+++%09%3Fplace+skos%3AprefLabel+%3FplaceName+.%0D%0A%0D%0A%09VALUES+%3Ftype+%7B+%22Foto%22+%22foto%22+%22Negatief%22+%22negatief%22+%22Glasnegatief%22+%22glasnegatief%22+%22Dia%22+%22dia%22+%22Kleurendia%22+%22kleurendia%22+%22Lichtbeeld%22+%22lichtbeeld%22%7D%0D%0A%0D%0A+++%09%3Fcho+dct%3Aspatial+%3Fplace+%3B%0D%0A++++++++dc%3Atype+%3Ftype+%3B%0D%0A++++++++dc%3Atitle+%3Ftitle+%3B%0D%0A++foaf%3Adepiction+%3Fimageurl+.%0D%0A+++%09FILTER+langMatches%28lang%28%3Ftitle%29%2C+%22ned%22%29%0D%0A%0D%0A%7D+LIMIT+10&format=application%2Fsparql-results%2Bjson&timeout=0&debug=on'
            break;
            default:
                break;
        }
    }
```