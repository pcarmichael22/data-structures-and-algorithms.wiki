Constructors : New Syntax
function DogWithWholeObj(wholeDogObj){
this.name = doggo.name
this.weight = doggo.weight
this.cute = doggo.cute
}

This is used when all your objects are coming from one place to the constructor function. This is useful and cleaner than if you are passing object properties into the constructor.

$(() => Horn.readJSON());

This is like document.ready, this 

HandleBars.js
-to use handlebars , use the cdn
https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/4.1.2/handlebars.min.js

<div class="entry">
  <h1>{{title}}</h1>
  <div class="body">
    {{body}}
  </div>
</div>

<script id="entry-template" type="text/x-handlebars-template">
  <div class="entry">
    <h1>{{title}}</h1>
    <div class="body">
      {{body}}
    </div>
  </div>
</script>

var source   = document.getElementById("entry-template").innerHTML;
var template = Handlebars.compile(source);

//get the html
$('dog-template').html();

//make a function to build copies
const renderDogWithHandleBars = Handlebars.compile();

get some data
dogsAndCats.forEach(dogOrCat => {
new Dog(dogOrCat);)}
-make sure they add their data to a new array Dog.allDogs = [];

turn that data into html that matches our template
Dog.allDogs.forEach(dog => {
const dogHtml = renderDogsWithHandleBars();
$('#dogs').append(dogHtml);
)};


FLEX BOXES
-Flex boxes are a shorthand for making calculations to keep things in the order for a float based layout.
-Flow - left to right until it runs out of space, wrap, justify-content - where you want overflow to go, flex-direction: wrap


SHRED TALK
.sort()
sorts arrarys with numbers from low to high
only looks at the first character



