### router-routes

It is used  as a route controller in other to determine which page to be rendered.
It will detect the specific link which you click on.


##### Important

If you miss-Wrote it or omitted it the component won't be rendered.


### link 
 It's job is to identify the current path


### components
As its name can describe it, it takes care of your component or pages to be rendered inside of the index page at the root base.

#### Important :
As we mentioned earlier there are two ways to use components in our router-routes .

1.- web component based

2.- functional component based


##### Example with functional component based :


```html
<router-routes link ="/" components ="`${Home()}`" />
<router-routes link ="/about" components ="`${About()}`" />
<router-routes link ="/contact" components ="`${Contact()}`" />

```

##### Example with web component based :

```html
<router-routes link ="/" components ="`${<home-page/>}`" />
<router-routes link ="/about" components ="`<about-page/>` />
<router-routes link ="/contact" components ="`<contact-page/>`" />

```
