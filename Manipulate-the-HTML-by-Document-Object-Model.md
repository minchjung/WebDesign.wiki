
#### 📌 **Create** the element 
>  `document`.`createElement`('div')   

#### 📌 **Get** the element 
>  `document`.`querySelector`('main')   
>  (`tag`, `id`, `class`)    

#### 📌 **Set** the element 
> theElement.`textContent`='text!!'  

#### 📌 **Set** the attribute 
> theElement.`classList.add`('class_name')  
> ⭐  `setAttribute`(attribute, name)   

#### 📌 **Append** to the tree 
> node_of_tree.`append`(the_element_to_add)   

#### 📌 **Delete** the element 
> theElement.`remove()`   ⬅️ delete the target element   
> theElement.`removeChilde`(theElement.`firstChild`) ⭐ delete the target's first child     
> theElement.`innerHTML`=""  ⬅️ delete the target and all of its child   
> ⭐ For the loop    
    ▶️  theElement.`children`.`length`  
#### for Each in dumbest way 
```js
const tweets = document.querySelectorAll('.tweet')
tweets.forEach(function(tweet){ // how you use forEach ?? wasnt it to have the shorten code??  
    tweet.remove();  // or was it clarify enough ?? very Ridiculous
})
```
#### 📌 NodeList ➡️ Array `JS` [🔗 ](https://attacomsian.com/blog/javascript-convert-nodelist-to-array)  

1.  ```js 
     const arr = Array.from(nodeList)
    ``` 
2.  ```js
    const arr = [...nodeList];
    ```
#### 📌 ~~NodeList ⬅️ Array `JS`~~  No Way 
#### 📌 Difference between DOM node and element [🔗 ](https://dmitripavlutin.com/dom-node-element/) 
> Node on upper class in hierarchy DOM structure
#### 📌 DOM to know !! 
> 1. **Document object**(`DOM`) approaches to the root document(`HTML`)  
> 2. **Window object**(`BOM`) approaches to the Browser  
> 3. `DOM` can manipulate the **HTML** and `JS` can manipulate the `DOM`  