# Previous Notes

## Tailwind Cheatsheet

[https://umeshmk.github.io/Tailwindcss-cheatsheet/](https://umeshmk.github.io/Tailwindcss-cheatsheet/)

[https://www.shortcutfoo.com/app/dojos/tailwind-flexbox/cheatsheet](https://www.shortcutfoo.com/app/dojos/tailwind-flexbox/cheatsheet)

## Tailwind Used Things

overflow-scroll —----> for adding scroll to overflow content from disrupting screen

<img src=".gitbook/assets/unknown.png" alt="" height="439" width="504">

list-none —--> for removing disc in \<li>

h-screen —---> to give height of full screen i.e. visible viewport&#x20;

### text-size

text-sm/base/xl/2xl/3xl/4xl —> to set font size

4xl = h1

3xl=h2

xl=h3

base=paragraph size

sm=11 px



mb-2 —-> to give proper space at element's bottom

\
<br>

### Underline:

underline&#x20;

underline-offset-\<size>

decoration-\<color>-\<shade> //color for underline

decoration-\<thickness> // size of underline

decoration-\<style> // wavy, double

<br>

### Text Styling

text-\<color>-\<shade> //color of text

text-opacity-\<shade> //opacity of text

text-\<size> //size of text

text-\<alignment> //alignment of text

<br>

### Background Color

bg-\<color>-\<shade>

<br>

### Gradient

bg-gradient-to-{direction} from-{color} via-{color} to-{color}

<br>

Image covers the entire parent div

object-cover

<br>

### Border Radius

rounded-\<size>&#x20;

<br>

### Font Styling

font-\<style> //mono, serif, sans

font-bold

font-thin

<br>

Italic:

italic

<br>

list:

list-\<style> //none

<br>

### Visibility

Hide elements:

hidden

<br>

Display (Opposite to hide):

block

<br>

Padding

p-\<size>   /\* All sides \*/

px-\<size>  /\* Horizontal (left and right) \*/

py-\<size>  /\* Vertical (top and bottom) \*/

pl-\<size>  /\* Left \*/

pr-\<size>  /\* Right \*/

pt-\<size>  /\* Top \*/

pb-\<size>  /\* Bottom \*/

<br>

Margin

m-\<size>   /\* All sides \*/

mx-\<size>  /\* Horizontal (left and right) \*/

my-\<size>  /\* Vertical (top and bottom) \*/

ml-\<size>  /\* Left \*/

mr-\<size>  /\* Right \*/

mt-\<size>  /\* Top \*/

mb-\<size>  /\* Bottom \*/

<br>

Flexbox

flex

flex-\<direction> // row or column

<br>

Justify Content

justify-\<option>

<br>

Align Items

items-\<option> //start,end,center

<br>

Responsive Design

sm  /\* Small devices \*/

md  /\* Medium devices \*/

lg  /\* Large devices \*/

xl  /\* Extra large devices \*/

<br>

Sizing

h-\<size>

w-\<size>

<br>

Borders

border

border-\<size>

border-\<color>

<br>

Hover States

hover:\<utility>

\
\
<br>

for dynamic styles: using JavaScript objects

<br>

for static styles: applying Tailwind classes in a separate CSS file

<br>

## 1.Inline&#x20;

<img src=".gitbook/assets/unknown (1).png" alt="" height="404" width="678">

<img src=".gitbook/assets/unknown (2).png" alt="" height="232" width="644">

\
<br>

&#x20;applying Tailwind classes in a separate CSS file for static styles and using JavaScript objects for dynamic styles.

<br>

## 3. Using JavaScript Objects:

Put classes in a styles object for tailwind css

write the converted classname of tailwind in styles object

<br>

make this code prettier

<br>

* Here, no need to use @apply. The @apply directive is specific to CSS and allows you to apply Tailwind utility classes within a CSS file.
* Here, define your Tailwind classes as objects in JavaScript. This is more dynamic and useful if need to apply classes conditionally or if you prefer a JS-in-CSS approach.

### Single Object (you don't know)

<br>

const Button = () => (

&#x20;   \<button className={button}>

&#x20;       Click Me

&#x20;   \</button>

);

\
<br>

javascript/react

const button= {

&#x20;   button: "bg-blue-500 text-white font-bold py-2 px-4 rounded",

};

<br>

### Multiple Objects

const Button = () => (

&#x20;   \<button className={styles.button}>

&#x20;       Click Me

&#x20;   \</button>

);

\
<br>

javascript/react

const styles = {

&#x20;   button: "bg-blue-500 text-white font-bold py-2 px-4 rounded",

&#x20;   container: "bg-white p-6 rounded-lg m-auto shadow-lg w-96",

&#x20;   heading: "text-3xl text-center font-bold text-gray-700 mb-6",

&#x20;   label: "block text-sm font-medium text-gray-600",

&#x20;   grid: "grid grid-cols-3 gap-4 mb-4",

&#x20;   select:"border-gray-300 border-\[1.5px] p-1 focus:outline-none"

};

\
\
<br>

### - Writing multiple classes

<br>

className={${styles.countInput} ${styles.countInputEnabled\}}

\
<br>

const Button = () => (

&#x20;   \<button className={${styles.button} ${styles.buttonEnabled\}}>

&#x20;       Click Me

&#x20;   \</button>

);

<br>

The className={${styles.countInput} ${styles.countInputEnabled\}} syntax is a way to combine multiple class names from the styles object into a single className attribute for a React component.

<br>

Template Literals:

<br>

The ${} syntax inside the backticks (\`\`) is used to embed expressions into a string. In this case, ${styles.countInput} and ${styles.countInputEnabled} are expressions that are evaluated to their respective string values.

<br>

## 2. @apply \[when need so much css]

when need :hover :active (rare things) in much quantity

for ex: hover:bg-red-500 hover:w-\[45px] hover:h-\[28px]

<br>

create a new class in another css file. then use @apply to use required tailwind classes.

<br>

/\* styles.css \*/

.mybutton {

&#x20; @apply m-auto p-4 rounded-md bg-blue-200 transition;

}

<br>

.mybutton:hover {

&#x20; @apply bg-blue-400 -translate-y-2 -translate-x-2 scale-110 shadow-2xl shadow-blue-400 text-white;

}

\
<br>

import './styles.css';

<br>

const Button = () => (

&#x20; \<button className="mybutton">

&#x20;   Click Me

&#x20; \</button>

);

<br>

export default Button;

<br>

Now, if you set the mybutton class on the button, the hover will also work.

## -

<br>

## SETTING CUSTOM CSS

<br>

combine multiple utility classes

/\* tailwind.config.js \*/

module.exports = {

&#x20; theme: {

&#x20;   screens: {

&#x20;     'sm': '576px',

&#x20;     // => @media (min-width: 576px) { ... }

<br>

&#x20;     'md': '960px',

&#x20;     // => @media (min-width: 960px) { ... }

<br>

&#x20;     'lg': '1440px',

&#x20;     // => @media (min-width: 1440px) { ... }

&#x20;   },

&#x20; }

}

\
<br>

and then use them :)

<br>

\<div class="md:max-xl:sr-only">

&#x20; \<!-- ... -->

\</div>

\
<br>

## To give space

m-0: 0px

m-px: 1px

m-1 : 4px

m-2: 4\*2 px

m-3: 4\*3 px

<br>

m-2: 8px

m-2.5: 10px

m-3: 12px

### margin

m

mt mb ml mr

mx

my

<br>

ms  (margin inline start)

me  (margin inline end)

<img src=".gitbook/assets/unknown (3).png" alt="" height="205" width="680">

### space between

space-x-

space-y-

### padding

p

pt pb pl pr

px

py

<br>

ps  (padding inline start)

pe  (padding inline end)

<br>

For Complex Cases like grids, layouts that wrap, or situations where the children are rendered in a complex custom order rather than their natural DOM order.

—-------->use gap whenever possible

or add margin to every element with a matching negative margin on the parent:

\<div class="flow-root">

&#x20; \<div class="-m-2 flex flex-wrap">

&#x20;   \<div class="m-2 ...">\</div>

&#x20;   \<div class="m-2 ...">\</div>

&#x20;   \<div class="m-2 ...">\</div>

&#x20; \</div>

\</div>

<br>

gap

gap-x-

gap-y-

<br>

<img src=".gitbook/assets/unknown (4).png" alt="" height="156" width="186">

<img src=".gitbook/assets/unknown (5).png" alt="" height="67" width="397">

<img src=".gitbook/assets/unknown (6).png" alt="" height="221" width="613">

\
<br>

<img src=".gitbook/assets/unknown (7).png" alt="" height="395" width="735">

<br>
