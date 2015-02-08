## Atomic design pattern and Orion Cli
Original Atomic Design Patterns
> Atoms > Molecules > Organisms > Templates > Pages

Meteor specific cli commands
* routes
* publication

Referencer
http://atomicdesign.bradfrost.com/chapter-2/


###Added Orion-Cli

```bash
$ orion generate view
```
Adds view.html + view.js


```bash
$ orion generate routes
```
Adds route.js


```bash
$ orion generate model
```
Adds model.js + publication.js


```bash
$ orion generate module
```
Adds module.scss + module.html + module.js


```bash
$ orion generate scss
```
Adds stylesheet.scss


```bash
$ orion generate layout
```
Adds layout.html


```bash
$ orion generate common
```
Adds common.html

