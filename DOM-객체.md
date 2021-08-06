```js
const tweetDiv = document.createElement('div'); // create element 
const container = document.querySelector('#container'); // get element (specified #, . , tag)

tweetDiv.textContent = 'you do nothing for this so far called education '// set text into the element
container.append(tweetDiv) // append to tree 
tweetDiv.classList.add('tweet'); // class add to the element 

tweetDiv.remove(); // delete the target element 
container.innerHTML=""; // delete the target and all of its child; 
```
