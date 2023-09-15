### Functional based.
As its name can describe it , it is just a function that return html elements inside of a return keyword and brackets.

#### Example with functional based component

```html
const  Contact = () => {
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

Remember that is different from web components , that means you can't use it the same way.

You should use it the same way you used to call function once needed, because it is just a normal function.