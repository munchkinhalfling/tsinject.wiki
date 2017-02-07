# Create the tutorial app
## Step 1
Follow the instructions in [the README](https://github.com/munchkinhalfling/tsinject/blob/master/README.md).
## Step 2
open index.html and look at the contents. It should look something like this:
```
<!doctype html>
<html>
  <head>
    <title>[the app name you entered]</title>
    <script src='tsinject.js'></script>
  </head>
  <body>
    <script>
      // your tsinject code here!
    </script>
  </body>
</html>
```
### Step 3
Now, let's get coding!  
First, add `<div id='test'></div>` to the body, before the script.  
All the other work we'll be doing will be in the `<script>` tag in the body.  
So, replace `// your tsinject code here` with:
```
var main = tsinject.resolve($doc => {
  // @inject $doc
  $doc.select('#test').innerHTML = 'Testing... Testing...';
});
```
Whoa! What's this? `@inject`? `$doc`?  
Cliffhanger alert! See you in the [next page](https://github.com/munchkinhalfling/tsinject/wiki/What-does-all-this-mean%3F%3F%3F)!