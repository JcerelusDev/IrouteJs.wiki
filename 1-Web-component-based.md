### Web component based 
Web Component is a native way used by javascript to allow developers building their own custom element.

With web component we have the ability to divide our code into multiple blocks to organize our Ui.

#### Mini Example of web component :

```javascript


const template = document.createElement("template")
template.innerHTML =`
<h3>About page component</h3>
<p>This is a web component based page rendering

</p>
`

class AboutPage extends HTMLElement{
constructor(){
super()

var shadow = this.attachShadow({mode:"open"})
shadow.appendChild(template.content.cloneNode(true))


}



}

customElements.define("about-page",AboutPage)
```

You may look over the internet for further info about web component.

### How are we gonna use it ?

There are two ways :

```html
<about-page></about-page>
```

Or
```html
<about-page />
```

Remember we must use a dash for custom element.