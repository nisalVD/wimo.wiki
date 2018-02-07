# Instructions to alter sections of the code:

_**NOTE: It is preferable to use SVG files while customising your images as they scale properly with the various components. PNGs and JPGs will likely produce undesirable results.**_

## Material UI Theme Customisation---

You can select from the colours offered by Material-UI Color Palette http://www.material-ui.com/#/customization/colors

[url=https://ibb.co/gu1SYx][img]https://preview.ibb.co/cePgtx/material_ui_themes_1.png[/img][/url]
[url=https://imgbb.com/]image uploader[/url]

Set the colour of your choice in 'WimoTheme.js' as shown

[url=https://ibb.co/gGGi6H][img]https://preview.ibb.co/b0uEDx/material_ui_themes_2.png[/img][/url]
[url=https://imgbb.com/]image uploader[/url]

Be sure to add the color in the import section at the head of the page

[url=https://ibb.co/i6gVLc][img]https://preview.ibb.co/kHssYx/material_ui_themes_3.png[/img][/url]
[url=https://imgbb.com/]image uploader[/url]

See your results!

[url=https://imgbb.com/][img]https://image.ibb.co/idzT6H/material_ui_themes_4.png[/img][/url]
[url=https://imgbb.com/]image uploader[/url]

Alternatively can enter RGB or Hex value strings to change the color of the various components, this does not require an entry in the header.

[url=https://ibb.co/dGGEfc][img]https://preview.ibb.co/fpsn0c/material_ui_themes_5.png[/img][/url]
[url=https://imgbb.com/]image uploader[/url]

Results:

[url=https://ibb.co/d6Pd6H][img]https://preview.ibb.co/mhdS0c/material_ui_themes_6.png[/img][/url]
[url=https://imgbb.com/]image uploader[/url]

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
- Put your image file into ‘**src/imgs**’. Open the ‘NavBar.js’ file (src/components/molecules/NavBar.js) and change **line 9**.

![navbarlLine9](https://preview.ibb.co/nvo0Lc/navbar_Page_Line9.jpg)

Example --> import logo from "../../imgs/**example.jpg**"; (replace to your logo image file name)

##Customize Device Display Settings

To access the display settings for the device, click the cog icon on the right-hand-side of the current status bar, just under the device name. 
[url=https://ibb.co/ffv70c][img]https://preview.ibb.co/chSy6H/device_display_settings_1.png[/img][/url]

A popup menu will appear on the right hand side

[url=https://ibb.co/hjoS0c][img]https://preview.ibb.co/fBDufc/device_display_settings_2.png[/img][/url]

You can rename your device by changing the text in the 'device name' field at the top. Click the named fields underneath to toggle the statistics you want to monitor on and off. 

You can also set alerts to the be sent to a specific phone number, you can toggle the 'Alert Settings' to send text alerts of your choosing. You can set the 'Phone Number' field to define which phone you want the alerts to be sent to. Change the 'Alert Message' to alter the message that gets sent to the phone.

Be sure to press the 'Save' button to save your changes at the bottom when you're done, or cancel if you don't want to make changes and exit.

 

