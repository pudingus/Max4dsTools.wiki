_This page is work in progress_

![2020-10-29_16-47-31_Game__](https://user-images.githubusercontent.com/39903631/97597960-b264ab80-1a06-11eb-89c6-9bfb224cefca.jpg)

Create mesh (plane, rectangle, ...) and make sure front faces are facing in the Y+ direction.  
And 'reset XForm' - the object needs 0;0;0 rotation or you'll get weird results. 

Open '4ds Object Parameters', add params and set object type to 'Mirror'.

When player is beyond the active range, all rendering for the mirror is turned off and the mirror's color turns into 'Background Color'.

Next you need to mark the area inside which all objects will be reflected.
Create a Dummy and name it `$viewbox`. Set the mirror as parent. Any object touching this box will be reflected. 

![2020-10-29_16-32-35_3dsmax](https://user-images.githubusercontent.com/39903631/97595893-74ff1e80-1a04-11eb-9858-a6d9e41a727e.png)
