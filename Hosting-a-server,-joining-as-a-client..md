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

start SS3D.exe -ip=localhost -ckey=clientUserName -skipintro

This will launch the client and connect you to the local server. Replace "clientUserName" by any username you want.




# Hosting inside of the editor.





# Joining the host inside of the editor.

 
# TroubleShooting

### Nothing appearing on the server page when hosting

Check the host username in the command 
`start SS3D.exe -host -ckey=hostUsername -skipintro`

It must exactly correspond to whatever username is present in the "permissions.txt" file, in the "Config" folder in the "Builds" folder.