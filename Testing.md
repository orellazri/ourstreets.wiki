## Testing Strategy

```diff
- TBA
```


## Test Cases

### App Home Page Screen

|Test ID|Test Description|Pre Conditions|Test Steps|Test Data (inputs)|Expected Results|Actual Results|Pass/Fail|
|:-:|--------------------|--------------|----------|------------------|----------------|--------------|---------|
|01 |App home page screen             |1. App is closed <br>        |                                                                                 1. Tap the app's icon to open the app. <br><br>                                                                                                             2. Top–left corner of the screen should show the organization logo. <br><br>                                                                           3. Top–right corner of the screen should show the icon for the options menu. <br><br>                                                                              4. Click on the options menu icon. <br><br>                                                                                                                 5. Click on the X to close the options menu. <br><br>                                                                                                  6. Center of the screen should show a caption that prompts the users to report a hazard, as well as a big, round red button. <br><br>                           7. Bottom-center of the screen should show current date and current time.<br><br>                                                                      8. Click on the red button in the middle of the screen.<br><br>                                                                                         |None                                                                 |                                                                                                                                             1. App is now open on _Home Page Screen_ [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578680-3c7c1b54-0282-477a-8fd0-c2294ad43f7f.png) <br><br>                                                                                                                            2. Logo on the screen matches [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578680-3c7c1b54-0282-477a-8fd0-c2294ad43f7f.png). <br><br>                                                                                                                            3. Options menu icon on the screen matches [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578680-3c7c1b54-0282-477a-8fd0-c2294ad43f7f.png).<br><br>                                                                                                                         4. _Guest Options Menu_ drop-down opened. [Compare with this screen](https://user-images.githubusercontent.com/32670283/158579804-b9878577-9cef-4bcf-a977-5f0a4fa9ca94.png). <br><br>                                                                                                                      5. Options menu drop down closed, app's home page is visible again.<br><br>                                                                                    6. Caption and button on the screen match [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578680-3c7c1b54-0282-477a-8fd0-c2294ad43f7f.png).<br><br>                                                                                                                               7. Date and time on the screen match current date and time, in this format: [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578680-3c7c1b54-0282-477a-8fd0-c2294ad43f7f.png).<br><br>                                                                                 8. _Document The Hazard_ is shown [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578692-f07a6746-d903-470c-af16-9fc6411734bb.png).<br><br>|||

### Reporting a Hazard Using The Camera

[ ] Test that 0 pictures in the report is 🟥 <br>
[ ] Test that over 3 picture is 🟥 <br>
[ ] Test that you can come back from camera without crashing

|Test ID|Test Description|Pre Conditions|Test Steps|Test Data (inputs)|Expected Results|Actual Results|Pass/Fail|
|:-:|--------------------|--------------|----------|------------------|----------------|--------------|---------|
|02 |Reporting a hazard using the camera  |1. App open on _Document The Hazard_ [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578692-f07a6746-d903-470c-af16-9fc6411734bb.png).<br>    |                                                                                 1. Round, red button on the right should show a Camera icon with the caption "Camera". <br><br>                                                                                                             2. Tap the Camera button. <br><br>                                                                                                                           3. Take 3 pictures. <br><br>                                                                                                                                                                                                                          |None                                                                 |                                                                                                                                             1. Button, icon and caption all match [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578692-f07a6746-d903-470c-af16-9fc6411734bb.png).<br><br>                                                                                                                            2. ?? Phone's camera opened. <br><br>                                                                                                                            |||

### Reporting a Hazard Using The Gallery

|Test ID|Test Description|Pre Conditions|Test Steps|Test Data (inputs)|Expected Results|Actual Results|Pass/Fail|
|:-:|--------------------|--------------|----------|------------------|----------------|--------------|---------|
|03 |Reporting a hazard using the gallery |1. App open on _Document The Hazard_ [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578692-f07a6746-d903-470c-af16-9fc6411734bb.png).<br>    |                                                                                 1. Round, red button on the left should show a Landscape icon with the caption "Gallery". <br><br>                                                                                                             2. Tap the Gallery button. <br><br>                                                                                                                   |None                                                                 |                                                                                                                                             1. Button, icon and caption all match [Compare with this screen](https://user-images.githubusercontent.com/32670283/158578692-f07a6746-d903-470c-af16-9fc6411734bb.png).<br><br>                                                                                                                            2. ?? Phone's gallery opened. <br><br>                                                                                                                            |||


|Test ID|Test Description|Pre Conditions|Test Steps|Test Data (inputs)|Expected Results|Actual Results|Pass/Fail|
|:-:|--------------------|--------------|----------|------------------|----------------|--------------|---------|                                                                 
|04 |Reporting a hazard of different types|
|05 |Sign-in via Facebook                 |
|06 |Sign-in via Google                   |
|07 |Reporting without signing-in         |
|08 |Report summary & edit option         |
|09 |Report-sent screen                   |
|10 |Reports history screen               |
|11 |Sign-up process                      |
|12 |Options header for members/guests    |
|13 |Who we are screen                    |
|14 |Media screen                         |
|15 |Reports map screen                   |

### Notes

3. Possible to reduce test cases by combinations (camera + type_1, gallery+type_2, etc.)
4. Test DB and mail system?
5. Iterations - a test case might fail the first time like Noa wanted but pass after a fix
6. Update risks, make sure tests relate to requirements
7. unit tests? automatic scripts? ==> possible with Jest and react_testing_library

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```