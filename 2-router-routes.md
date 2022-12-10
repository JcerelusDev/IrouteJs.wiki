### router-routes

It is used to as a route controller in other to determine which page to be rendered.
It will detect the specific link which you click on.


##### Important

If you miss-Wrote it or omitted it the component won't be rendered.


### link 
 It's job is to identify the current path


### components
As its name can describe it, it takes care of your component or pages to be rendered inside of the index page at the root base.



```html
<router-routes link ="/" components ="Home"  />
<router-routes link ="/about" components ="About" />
<router-routes link ="/contact" components ="Contact" />


```


