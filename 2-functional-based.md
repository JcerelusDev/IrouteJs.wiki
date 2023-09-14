### Functional based.
As its name can describe it , it is just a function that return html elements inside of a return keyword and brackets.

#### Example if functional based component

```html
function Contact(){
return  (
`
<center>
<h3>Contact Page Component</h3>
<p>This is a functional based page rendering

<form>
<label for="Name ">Your Name</label>
<input type="text" />
<br/><br/>
<label for="E-mail ">Your Email</label>
<input type="mail" />
<br/><br/>
<input type="submit" value="Submit" />
</form>
</center>
`
)
}
```