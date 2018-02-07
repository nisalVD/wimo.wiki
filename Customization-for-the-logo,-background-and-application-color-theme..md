# Instructions to alter sections of the code:

NOTE: It is preferable to use SVG files while customising your images as they scale properly with the various components. PNGs and JPGs will likely produce undesirable results.


## Customization of login page (Login.js)---
### Changing the Logo

- Put your image file into ‘**src/imgs**’. Open the ‘Login.js’ file (src/pages/Login.js) and change **line 10**. 

![loginLine10](https://preview.ibb.co/hNjhgH/login_Page_Line10.jpg)

Example --> Import Logo from "../imgs/**example.svg**"; (replace to your logo image file name)
 
### Changing the background image/color (choose one option)

- Put your image file into ‘**src/imgs**’. Open the Login.js file (src/pages/Login.js) and change **line 12**.

![loginLine12](https://preview.ibb.co/hHgOox/login_Page_Line12.jpg)

Example --> import backgroundImageFile from "../imgs/**example.svg**"; (replace to your background image file name)

### Set a color for the background
- Open the ‘Login.js’ file (src/pages/Login.js) and change **line 61,62**. 

![loginBackGroundColor](https://preview.ibb.co/jjr3MH/login_Page_Color_Toggle.jpg)

Line 61 change false to true (when false backgroundColor is disabled, when true backgroundColor is enabled)

Line 62 put color hex code (don’t forget to put  “ ”)

Example -->  backgroundColor = **“#C8C8C8”**

## Customization of Navbar ---
- Put your image file into ‘**src/imgs**’. Open the ‘NavBar.js’ file (src/componets/molecules/NavBar.js) and change **line 9**.

![navbarlLine9](https://preview.ibb.co/nvo0Lc/navbar_Page_Line9.jpg)

Example --> import logo from "../../imgs/**example.jpg**"; (replace to your logo image file name)


 

