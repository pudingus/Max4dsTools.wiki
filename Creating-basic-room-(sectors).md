Sectors have to be prefixed with "sector"  
Portals have to be prefixed with "$portal". You can name ther objects however you like

## Creating a basic room ##

Create a box and convert it to Editable Poly. Name it "exterior"  
Cut out a door. Selected the cut out polygon and detach it. Name it "$portal"

![](https://i.imgur.com/acYuaNl.png)

Clone "exterior" and name it "interior".  
Select all interior faces and flip them, so they're facing inwards.


Select "interior" and clone it again, name it "sector" this time.

You should now have 4 objects:
- exterior
- $portal
- interior
- sector

You can optionally set object colors for sectors and portals. I use yellow for sectors, purple for portals.  
There's a hole in our sector, we should fill it. Select the border where the hole is and Cap it.

![](https://i.imgur.com/0mh4KEL.png)

Now we have to setup a proper object hierarchy. Put "$portal" and "interior" under "sector"

![](https://i.imgur.com/x7Tnbgr.png)

You can optionally apply some textures to your walls, and add some objects like a Teapot, so you can take a drink ;)

This is how the room looks in 3ds Max

![](https://i.imgur.com/ejExHMq.png)

Now just export it, and put the object in the map, and add some lights in DCED.

And this is how it looks ingame.
![](https://i.imgur.com/RdlKPVO.jpg)
![](https://i.imgur.com/LTo9xUA.jpg)
