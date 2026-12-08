## DOM

DOM ka matlab hota hai **Document Object Model**.

Ye basically **HTML / XML document ka programming interface** hota hai jo JavaScript ko page ke elements ko **read, change, add aur delete** karne ki power deta hai.

Jab browser koi HTML page load karta hai, to woh us HTML ko ek **tree structure** me convert kar deta hai jise **DOM tree** kehte hain

## Element Selectors

### Select By ID

```html
<h1 id="heading">JavaScript with Chai aur Code</h1>
<p id="subtitle">Amazing playlist</p>
<script>
  const heading = document.getElementById("heading");
  console.log(heading);
</script>
```

### Select By Class

```html
<h1 id="heading" class="title">JavaScript with Chai aur Code</h1>
<p class="subheading">Amazing playlist</p>
<script>
  const subheading = document.getElementsByClassName("subheading");
  console.log(subheading);
</script>
```

### querySelector()

`querySelector()` in JavaScript is a powerful method used to select and retrieve the first element that matches a specified CSS selector from the document.

Parameters:

- `selectors`: A string containing one or more valid CSS selectors.

**By ID.**

```html
<h1 id="myId">JavaScript with Chai aur Code</h1>
<script>
  const myElement = document.querySelector("#myId");
  console.log(myElement);
</script>
```

**By class.**

```html
<article class="article">Amazing playlist</article>
<script>
  const firstArticle = document.querySelector(".article");
  console.log(firstArticle);
</script>
```

**By Tag Name.**

```html
<div>First div</div>
<script>
  const firstDiv = document.querySelector("div");
  console.log(firstDiv);
</script>
```

**By Attribute.**

```html
<video autoplay></video>
<script>
  const autoplayElement = document.querySelector("[autoplay]");
  console.log(autoplayElement);
</script>
```

### querySelectorAll()

Ye woh sare nodes ko return karta hai jo given selector se match karte hain, unlike `querySelector()` jo sirf first matching node return karta hai.

**Parameters**

A valid CSS selector.

**Return Type**

A NodeList.

```html
<p class="item">Item 1</p>
<p class="item">Item 2</p>
<script>
  const items = document.querySelectorAll(".item");
  console.log(items);
</script>
```

## Properties of Elements

Here, some properties and methods are directly accessible on DOM elements.

### id

Returns the value of the id attribute.

```html
<h1 id="heading" class="title">JavaScript with Chai aur Code</h1>
<p class="subheading">Amazing playlist</p>
<script>
  const heading = document.getElementById("heading");
  console.log(heading.id); // heading
</script>
```

### className

Returns the value of the class attribute.

```html
<h1 id="heading" class="title">JavaScript with Chai aur Code</h1>
<p class="subheading">Amazing playlist</p>
<script>
  const heading = document.getElementById("heading");
  console.log(heading.className); // title
</script>
```

## Methods of Elements

### getAttribute()

**Parameters**

Name of the attribute in string.

```html
<h1 id="heading" class="title">JavaScript with Chai aur Code</h1>
<p class="subheading">Amazing playlist</p>
<script>
  const heading = document.getElementById("heading");
  console.log(heading.getAttribute("class")); // title
</script>
```

**Return type**

Kisi bhi element ke kisi bhi attribute ki value return karta hai.

### setAttribute()

Kisi bhi attribute ki value set karne ke liye use hota hai.

**Parameters:** `attribute`, `value`

```html
<h1 id="heading" class="title">JavaScript with Chai aur Code</h1>
<script>
  const heading = document.getElementById("heading");
  heading.setAttribute("class", "asif");
  console.log(heading);
</script>
```

## Styling with JavaScript

You can use the `style` property with any DOM element, followed by a CSS styling property to apply CSS dynamically through JavaScript.

```html
<h1 id="heading" class="title">JavaScript with Chai aur Code</h1>
<script>
  const heading = document.getElementById("heading");
  heading.style.color = "green";
</script>
```

## Accessing Content and Values of Elements

### element.innerText

```html
<h1 id="heading">JavaScript is <span style="display: none">amazing</span></h1>
<script>
  const heading = document.getElementById("heading");
  console.log(heading.innerText); // JavaScript is
</script>
```

### element.textContent

```html
<h1 id="heading">JavaScript is <span style="display: none">amazing</span></h1>
<script>
  const heading = document.getElementById("heading");
  console.log(heading.textContent); // JavaScript is amazing
</script>
```

**Difference:**

`textContent` hidden elements ke andar ka text bhi return karta hai, even if their CSS property is `display: none`. `innerText` only visible text return karta hai.

### innerHTML

It returns the text along with the nested tags or HTML inside an element.

```html
<h1 id="heading">I love <span id="objectName">JavaScript</span></h1>
<script>
  const heading = document.getElementById("heading");
  console.log(heading.innerHTML);
</script>
```

## Convert NodeList or HTMLCollection into an Array

You can use the `from()` method of the Array class and pass a NodeList or HTMLCollection.

```js
const items = document.querySelectorAll(".item");
const itemsArray = Array.from(items);
console.log(itemsArray);
```

## How to get all children of an element

**HTML**

```html
<div id="parent">
  <p class="day">Monday</p>
  <p class="day">Tuesday</p>
  <p class="day">Wednesday</p>
  <p class="day">Thursday</p>
</div>
<script>
  const parent = document.querySelector("#parent");
  console.log(parent.children);
</script>
```

### How to get first child of an element

```html
<div id="parent">
  <p class="day">Monday</p>
  <p class="day">Tuesday</p>
</div>
<script>
  const parent = document.querySelector("#parent");
  console.log(parent.firstElementChild);
</script>
```

### How to get the last child of an element

```html
<div id="parent">
  <p class="day">Monday</p>
  <p class="day">Thursday</p>
</div>
<script>
  const parent = document.querySelector("#parent");
  console.log(parent.lastElementChild);
</script>
```

## How to get the next sibling of an element

Agar kisi element ka exact next sibling chahiye, to use `nextElementSibling`.

```html
<ul>
  <li id="item1">Pizza</li>
  <li id="item2">Burger</li>
  <li id="item3">Wrapper</li>
</ul>
<script>
  const item2 = document.querySelector("#item2");
  console.log(item2.nextElementSibling);
</script>
```

### How to get the previous sibling of an element

```html
<ul>
  <li id="item1">Pizza</li>
  <li id="item2">Burger</li>
  <li id="item3">Wrapper</li>
</ul>
<script>
  const item2 = document.querySelector("#item2");
  console.log(item2.previousElementSibling);
</script>
```

### How to get the parent of an element

```html
<div id="parent">
  <p class="day" id="child">Monday</p>
</div>
<script>
  const child = document.querySelector("#child");
  console.log(child.parentNode);
</script>
```

## Creating a new element

```html
<div id="parent"></div>
<script>
  // Create an element
  const child = document.createElement("p");

  // Set the id attribute
  child.setAttribute("id", "day1");

  // Create and add text
  const textNode = document.createTextNode("Monday");
  child.append(textNode);

  // Add the element to the page
  const parent = document.getElementById("parent");
  parent.appendChild(child);
</script>
```

## How to replace an element with a new one in the DOM

1. Select the element.
2. Call `replaceWith()` on the selected element.
3. Pass the new element as an argument.

```html
<ul id="list">
  <li id="item1">Aloo</li>
  <li id="item2">Gobhi</li>
  <li id="item3">Matter</li>
</ul>
<script>
  const item3 = document.querySelector("#item3");

  const newItem = document.createElement("li");
  newItem.setAttribute("id", "item3");
  newItem.append(document.createTextNode("Tamatar"));

  item3.replaceWith(newItem);
</script>
```

## How to remove an element from the DOM

1. Select the element.
2. Call the `remove()` method on it.

```html
<p id="element">This element will be removed</p>
<script>
  const element = document.getElementById("element");
  element.remove();
</script>
```
