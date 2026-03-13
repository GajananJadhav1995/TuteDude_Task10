# CSS Keyframe Animation – Orbit Rotation with Squeeze Effect

##  Project Overview

This assignment demonstrates the use of CSS Keyframe Animation to animate an image in the hero section of a laundry service webpage.

The animation is applied to the right-side hero image. The image moves in an orbit-like path while slightly stretching and squeezing at certain points to create a dynamic and engaging visual effect.

The animation is created using CSS `@keyframes`, along with the `transform` property.

---

## 🛠 Technologies Used

 HTML5
 CSS3
 CSS `@keyframes` Animation

---

##  Animation Description

The hero image moves along a small orbit path while changing its scale slightly to create a squeezing effect.

The animation runs continuously using the `infinite` keyword and moves smoothly using the `linear` timing function.

### Animation Effects

 Orbit movement using `translate()`
 Squeeze/stretch effect using `scale()`
 Continuous motion using `infinite` animation

---

##  CSS Animation Code

```css
.hero-right img{
width:80%;
animation: orbitMove 6s linear infinite;
}

@keyframes orbitMove{

0%{
transform: translate(0,0) scale(1,1);
}

25%{
transform: translate(20px,-20px) scale(1.1,0.9);
}

50%{
transform: translate(40px,0) scale(1,1);
}

75%{
transform: translate(20px,20px) scale(0.9,1.1);
}

100%{
transform: translate(0,0) scale(1,1);
}

}
```

---

##  How It Works

### 1. Animation Property

The animation is applied to the hero image.

```
animation: orbitMove 6s linear infinite;
```

Explanation:

| Property  | Description                    |
| --------- | ------------------------------ |
| orbitMove | Name of the keyframe animation |
| 6s        | Animation duration             |
| linear    | Smooth constant speed          |
| infinite  | Animation repeats forever      |

---

### 2. Keyframes

The `@keyframes` rule defines different stages of the animation.

 0% → Image starts at its original position
 25% → Moves upward and slightly squeezed
 50% → Moves to the right
 75% → Moves downward and stretched
 100% → Returns to the original position

This sequence creates a looping orbit-like motion.

---

##  Learning Outcome

Through this assignment, the following CSS concepts were practiced:

 CSS `@keyframes`
 CSS `animation` property
 `transform: translate()` for movement
 `transform: scale()` for squeeze/stretch effect
 Creating smooth continuous animations

---

## 📄 Author

Gajanan Jadhav

