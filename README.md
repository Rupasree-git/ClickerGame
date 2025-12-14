# Click Ripple Effect (JavaScript)

***A simple interactive script that creates colorful floating circles wherever the user clicks on the page.***

## Description
When the user clicks anywhere on the screen, a randomly colored circle labeled "HI" appears at the click position, stays for 5 seconds, and then disappears.

## Code
```js
const body=document.querySelector('body')
body.addEventListener('click',(e)=>{
    console.log(e.clientX,e.clientY)
    const circle=document.createElement('div')
    circle.classList.add('circle')
    circle.textContent = "HI";
    const color = ['red','blue','orange','green','pink','purple'];
    circle.style.backgroundColor=color[Math.floor(Math.random()*6)]
    circle.style.top=`${e.clientY-25}px`
    circle.style.left=`${e.clientX-25}px`
    body.append(circle)
    setTimeout(()=>{
        circle.remove()
    },5000)
})
