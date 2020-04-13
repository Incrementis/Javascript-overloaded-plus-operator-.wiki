# Welcome to the Javascript-overloaded-plus-operator- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-floating-point-overview-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-bitwise-operations-with-string-inputs-/wiki)
***

In Javascript the operator "**+**" allows not only to sum "**number**" values but also to concatenate two or more _**strings**_.

The operator has another interesting feature which permits turning a _**string**_ into a "**number**". 

With the help of an example this will be now explained:

_**1.**_ A text box in HTML is generated as follows

```html
<input type="text" id="txt_one">
```

_**2.**_ The value from the text box is fetched and converted as follows

```html
<script>
  var myValue = +document.getElementById("txt_one").value;
</script>
```

There is an issue here which is the lack of knowledge from my side, how the converting property is working!
If you at any rate know some explanation or better a valid source, please post it under the section [Issues](https://github.com/Incrementis/Javascript-overloaded-plus-operator-/issues/1) in this github project!Thank you very much!

🥇 _**The ISSUE has been solved!**_ by [by dotnetCarpenter](https://github.com/dotnetCarpenter)


## Content
Starting "**index.html**" in a web browser should show a content as seen below. 
![ERROR: Missing Picture](https://github.com/Incrementis/Javascript-overloaded-plus-operator-/blob/master/wiki_images/Figure1.jpg?raw=true)

There are three sections in the picture.

**1.** Section "**Addition**" allows to calculate the sum of two numbers.

**2.** Section "**Concatenating strings**" allows to concatenate two strings to one.

**3.** Section "**Pitfall examples**" shows some examples which can produce results that should be avoided.


The results could be displayed as shown in the picture below. 

![ERROR: Missing picture!](https://github.com/Incrementis/Javascript-overloaded-plus-operator-/blob/master/wiki_images/Figure2.jpg?raw=true)


The colored areas are just for a better readability in the wiki and are not part of the content.
To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.