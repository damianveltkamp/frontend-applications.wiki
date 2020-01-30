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