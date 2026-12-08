# Ex08 Event Registration Web Application
## Date:08.12.26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
PAGE1:
index html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >LOGIN</div>
<div class="div" ></div>
<div class="text-wrapper-2" >REGISTER</div>
<div class="text-wrapper-3" >Sports day event</div></div>
</body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BlackItalic", "weight": "900", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-BlackItalic";
  src: local("Inter-BlackItalic");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold Italic";
  src:local("Inter-SemiBold Italic");
}
style.css
.iphone-pro-max {
  background-color: #dfd21d;
  width: 100%;
  min-width: 964.77px;
  min-height: 971.09px;
  position: relative;
}

.iphone-pro-max .logo {
  position: absolute;
  top: 59px;
  left: 283px;
  width: 680px;
  height: 65px;
  transform: rotate(-0.12deg);
  aspect-ratio: 13.11;
}

.iphone-pro-max .rectangle {
  top: 460px;
  left: 330px;
  width: 225px;
  height: 46px;
  position: absolute;
  background-color: #d9d9d9;
  transform: rotate(-0.12deg);
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 467px;
  left: 393px;
  transform: rotate(-0.12deg);
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .div {
  top: 659px;
  left: 409px;
  width: 263px;
  height: 63px;
  position: absolute;
  background-color: #d9d9d9;
  transform: rotate(-0.12deg);
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 677px;
  left: 461px;
  transform: rotate(-0.12deg);
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 251px;
  left: 363px;
  transform: rotate(-0.12deg);
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

PAGE2:

index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max"><div class="text-wrapper">Names of the sports</div>
<div class="div">conducted</div>
<img class="star" src="img/star-1.svg" />
<div class="text-wrapper-2">circket</div>
<div class="text-wrapper-3">volley ball</div>
<img class="img" src="img/star-2.svg" />
<img class="star-2" src="img/star-3.svg" />
<div class="text-wrapper-4">football</div>
<img class="star-3" src="img/star-4.svg" />
<div class="text-wrapper-5">carrom</div>
<img class="star-4" src="img/star-5.svg" />
<div class="text-wrapper-6">chess</div>
<img class="star-5" src="img/star-6.svg" />
<div class="text-wrapper-7">kabaddi</div></div>
</body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold Italic";
  src: local("Inter-SemiBold Italic");
}
style.css
.iphone-pro-max {
  background-color: #cb4444;
  width: 100%;
  min-width: 869px;
  min-height: 1115px;
  position: relative;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 123px;
  left: 214px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .div {
  position: absolute;
  top: 181px;
  left: 309px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .star {
  position: absolute;
  top: 367px;
  left: 100px;
  width: 29px;
  height: 25px;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 366px;
  left: 151px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 438px;
  left: 151px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .img {
  position: absolute;
  top: 437px;
  left: 105px;
  width: 24px;
  height: 29px;
}

.iphone-pro-max .star-2 {
  position: absolute;
  top: 511px;
  left: 105px;
  width: 23px;
  height: 24px;
}

.iphone-pro-max .text-wrapper-4 {
  position: absolute;
  top: 508px;
  left: 151px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .star-3 {
  position: absolute;
  top: 591px;
  left: 103px;
  width: 25px;
  height: 28px;
}

.iphone-pro-max .text-wrapper-5 {
  position: absolute;
  top: 592px;
  left: 158px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .star-4 {
  position: absolute;
  top: 688px;
  left: 103px;
  width: 24px;
  height: 22px;
}

.iphone-pro-max .text-wrapper-6 {
  position: absolute;
  top: 685px;
  left: 158px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .star-5 {
  position: absolute;
  top: 799px;
  left: 105px;
  width: 29px;
  height: 30px;
}

.iphone-pro-max .text-wrapper-7 {
  position: absolute;
  top: 803px;
  left: 158px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

PAGE3:
index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><div class="text-wrapper" >Event registration form</div>
<div class="rectangle" ></div>
<div class="div" >Name</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Gender</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >Age</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >Ref no.</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-5" >email id</div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-6" >ph no.</div>
<div class="text-wrapper-7" >fill the details!</div>
<div class="text-wrapper-8" >THANK YOU!</div></div>
</body>

gobals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold Italic", "weight": "800", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold Italic";
  src: local("Inter-ExtraBold Italic");
}

style.css

.iphone-pro-max {
  background-color: #368b49;
  width: 100%;
  min-width: 730px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 76px;
  left: 91px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle {
  top: 228px;
  left: 215px;
  width: 215px;
  height: 33px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro-max .div {
  position: absolute;
  top: 217px;
  left: 67px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-2 {
  top: 310px;
  left: 226px;
  width: 204px;
  height: 34px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 305px;
  left: 67px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-3 {
  top: 428px;
  left: 231px;
  width: 193px;
  height: 35px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 417px;
  left: 67px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-4 {
  top: 547px;
  left: 231px;
  width: 184px;
  height: 37px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro-max .text-wrapper-4 {
  position: absolute;
  top: 540px;
  left: 57px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-5 {
  top: 678px;
  left: 226px;
  width: 202px;
  height: 38px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro-max .text-wrapper-5 {
  position: absolute;
  top: 678px;
  left: 43px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-6 {
  top: 810px;
  left: 231px;
  width: 224px;
  height: 34px;
  position: absolute;
  background-color: #d9d9d9;
}

.iphone-pro-max .text-wrapper-6 {
  position: absolute;
  top: 810px;
  left: 57px;
  width: 130px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-7 {
  position: absolute;
  top: 877px;
  left: 407px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
  color: #ffffff;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-8 {
  position: absolute;
  top: 901px;
  left: 215px;
  font-family: "Inter-ExtraBold Italic", Helvetica;
  font-weight: 800;
  font-style: italic;
```


## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2b9a80c8-9fa0-484d-8d55-e2abcfe3a2a3" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e5ea9cff-d009-4340-9510-8f3a625fbe5e" />



<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5d92d226-0af6-4062-ac9a-1e649073768f" />





## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
