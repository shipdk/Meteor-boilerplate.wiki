## Atomic design pattern and Orion Cli
Original Atomic Design Patterns
> Atoms > Molecules > Organisms > Templates > Pages

Meteor specific cli commands
* routes
* publication

Referencer
http://atomicdesign.bradfrost.com/chapter-2/


###Atomic Design Orion Cli



```bash
$ orion generate atom, molecule, organism, template, page
```
Adds name.html + name.scss + name.js

```html
<template name="name">
    <p>name</p>
</template>
```

```scss
/*------------------------------------*\
    #name
\*------------------------------------*/

@import "../../init";

.name {

}

```

```js
Template['name'].helpers({
});

Template['name'].events({
});

```

###To do:

```bash
$ orion generate collection
```
Adds layout.html


```bash
$ orion generate route
```
Adds common.html


### Style sheet generator 
* List all atoms
* List all Molecules
* Sets organismes in different views with different text ect.