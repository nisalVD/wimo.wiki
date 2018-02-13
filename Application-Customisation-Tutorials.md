# Instructions to alter sections of the code:

_**NOTE: It is preferable to use SVG files while customising your images as they scale properly with the various components. PNGs and JPGs will likely produce undesirable results.**_

## Material UI Theme Customisation (WimoTheme.js)

You can select from the colours offered by Material-UI Color Palette http://www.material-ui.com/#/customization/colors

![material_UI_themes_1](https://preview.ibb.co/cePgtx/material_ui_themes_1.png)

Set the color of your choice in 'WimoTheme.js' (src/styles/WimoTheme.js) as shown

![material_UI_themes_2](https://preview.ibb.co/b0uEDx/material_ui_themes_2.png)

Be sure to add the color in the import section at the head of the page

![material_UI_themes_3](https://preview.ibb.co/kHssYx/material_ui_themes_3.png)

See your results!

![material_UI_themes_4](https://image.ibb.co/idzT6H/material_ui_themes_4.png)

Alternatively can enter RGB or Hex value strings to change the color of the various components, this does not require an entry in the header.

![material_UI_themes_5](https://preview.ibb.co/fpsn0c/material_ui_themes_5.png)

Results:

![material_UI_themes_6](https://preview.ibb.co/mhdS0c/material_ui_themes_6.png)

### List of Material UI Customisation Options

_**NOTE: For the purposes of these demonstrations, the color 'greenA700' (#00C853) will be used to modify these elements**_

| Element | Sub-Element | Effect |
|---|---|---|
| 'chip:' | 'backgroundColor: greenA700' | ![muiE1](https://preview.ibb.co/jfMBdx/material_ui_element_1.png) |
| 'circularProgress:' | 'color: greenA700' |![muiE2](https://image.ibb.co/ei8JQc/material_ui_element_2.png) Note: Cannot alter??? |
| 'flatButton:' | 'primaryTextColor: greenA700' |![muiE3](https://preview.ibb.co/byKa5c/material_ui_element_3.png)|
| 'palette:' | 'textColor: greenA700' | ![muiE4-1](https://image.ibb.co/hrdPyx/material_ui_element_4_1.png)| 
| | | ![muiE4-2](https://preview.ibb.co/kfwoQc/material_ui_element_4_2.png) |
| | | ![muiE4-3](https://preview.ibb.co/bvmYrH/material_ui_element_4_3.png)|
| 'tabs:' | 'backgroundColor: greenA700' | Note: Currently Unused |
| 'textField:' | 'focusColor: greenA700' | ![muiE5](https://image.ibb.co/dfiJQc/material_ui_element_5.png)|
| 'toolbar:' | 'backgroundColor: greenA700' | ![muiE6](https://preview.ibb.co/haJ2kc/material_ui_element_6.png)|
| 'raisedButton:' | 'primaryColor: greenA700' | ![muiE7](https://image.ibb.co/jSkXkc/material_ui_element_7.png)|
| 'slider:' | 'selectionColor: greenA700' | ![muiE8-1](https://preview.ibb.co/fYGGBH/material_ui_element_8_1.png)|
|  | 'rippleColor: greenA700' | ![muiE8-2](https://image.ibb.co/g8ODrH/material_ui_element_8_2.png)|
| 'toggle:' | 'thumbOnColor: greenA700' | ![muiE9-1](https://preview.ibb.co/mjPskc/material_ui_element_9_1.png)|
|  | 'thumbRequiredColor: lightGreenA400' | Note: Deprecated??? |
|  | 'trackOnColor: 'greenA700' | ![muiE9-2](https://preview.ibb.co/ipF4yx/material_ui_element_9_2.png)|

While not directly related to Material UI, you can alter the color of the 'Current Status' and 'Data Analysis' boxes through the CSS file 'Devices.scss' (src/styles/sass/components/organisms/Devices.scss)

| Class | Property | Effect |
|---|---|---|
|.section-header| background-color:#00C853;| ![material_ui_element_10](https://preview.ibb.co/m0sZ5n/material_ui_element_10.png) ![img](https://preview.ibb.co/jzMVBS/material_ui_element_11.png)|

## Customisation of login page (Login.js)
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

## Customisation of Navbar (NavBar.js)
- Put your image file into ‘**src/imgs**’. Open the ‘NavBar.js’ file (src/components/molecules/NavBar.js) and change **line 9**.

![navbarlLine9](https://preview.ibb.co/nvo0Lc/navbar_Page_Line9.jpg)

Example --> import logo from "../../imgs/**example.jpg**"; (replace to your logo image file name)

## Customise Device Display Settings

To access the display settings for the device, click the cog icon on the right-hand-side of the current status bar, just under the device name. 
![device_display_settings_1](https://preview.ibb.co/chSy6H/device_display_settings_1.png)

A popup menu will appear on the right hand side

![device_display_settings_2](https://preview.ibb.co/fBDufc/device_display_settings_2.png)

You can rename your device by changing the text in the 'device name' field at the top. Click the named fields underneath to toggle the statistics you want to monitor on and off. 

You can also set alerts to the be sent to a specific phone number, you can toggle the 'Alert Settings' to send text alerts of your choosing. You can set the 'Phone Number' field to define which phone you want the alerts to be sent to. Change the 'Alert Message' to alter the message that gets sent to the phone.

Be sure to press the 'Save' button to save your changes at the bottom when you're done, or cancel if you don't want to make changes and exit.

## Customise the Spinner (CustomSpinner.js)

Open 'CustomSpinner.js' (src/components/CustomSpinner.js) to modify the loading spinner for the app. 'React-spinkit' is used to accomodate custom spinners. Checkout the github page and demo page for them with these links

**Github**
https://github.com/KyleAMathews/react-spinkit

**Demo Spinkit Spinners**
http://kyleamathews.github.io/react-spinkit/
 
![spinners2](https://preview.ibb.co/bLgVwS/spinners_2.png)

Use the demo page to identify whatever spinner that you desire and substitute the 'name' property accordingly.

![spinners1](https://preview.ibb.co/gvToi7/spinners_1.png)

If you need to modify the properties of the spinners further, consult the 'CustomSpinner' SCSS file (src/styles/sass/components/CustomSpinner.scss)



