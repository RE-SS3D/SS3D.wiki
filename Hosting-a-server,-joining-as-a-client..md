For the purpose of debugging (maybe even playing some days), this page explain how you can host a SS3D server and join as a client, in or outside the Unity editor.

# Hosting outside of the editor.

To host outside of the editor, first build SS3D in the "Builds" folder of your SS3D project.
You can then open a command prompt, move to the "Builds" folder and type :  

`start SS3D.exe -host -ckey=hostUsername -skipintro`

Replace hostUsername by whatever username is present in the "permissions.txt" file, in the "Config" folder in the "Builds" folder.
The username should have Administrator written on the same line in the "permissions.txt" file.

Once started, go to server setting and click on "start round" like in the picture below.

<img src="https://user-images.githubusercontent.com/14344825/210403775-67a1bc1a-1651-4e9a-b4f9-937f0014d85d.png" width="400">

The server is launched and you can join with a client now.

# Joining the host outside of the editor.

Start by hosting a server. Then, open a command prompt, move to the "Builds" folder and type (assuming your server is on the same machine as your client) : 

`start SS3D.exe -ip=localhost -ckey=clientUserName -skipintro`

This will launch the client and connect you to the local server. Replace "clientUserName" by any username you want.




# Hosting inside of the editor.

The steps are similar to joining inside the editor as a client.

In the Unity editor, find the scene called Startup. 

<img src="https://user-images.githubusercontent.com/14344825/210408129-5037ea9b-4c02-493d-b679-e8faa23973fa.png" width="300">

In the scene, you should find a gameObject called "Application State Manager".
Verify that the checkboxes "Testing Server In Editor" and "Testing Client In Editor" are ticked.

<img src="https://user-images.githubusercontent.com/14344825/210410983-1426297e-700e-4354-948a-2396fc787746.png" width="400">

Press the Play button of the Unity editor to launch the server.


# Joining the host inside of the editor.

First, start by hosting a server, outside of the editor or in another editor instance.

In the Unity editor, find the scene called Startup. 

<img src="https://user-images.githubusercontent.com/14344825/210408129-5037ea9b-4c02-493d-b679-e8faa23973fa.png" width="300">

In the scene, you should find a gameObject called "Application State Manager".
Untick the "Testing Server In Editor" checkbox.

<img src="https://user-images.githubusercontent.com/14344825/210408581-d5a64308-26f5-4119-9be9-d9519d2e20d7.png" width="400">

Simply press the Play button of the Unity editor and you should join the host.

 
# TroubleShooting

### Nothing appearing on the server page when hosting

Check the host username in the command 
`start SS3D.exe -host -ckey=hostUsername -skipintro`

It must exactly correspond to whatever username is present in the "permissions.txt" file, in the "Config" folder in the "Builds" folder.