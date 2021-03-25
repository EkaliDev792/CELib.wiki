## # Utilitaires



- CELib.GetPercentage(num, effectif)
  - Récuperer un pourcentage, exemple 320 de 400 = 80%

`print(CELib.GetPercentage(320, 400))`


![](https://i.imgur.com/D1Kloiy.png)

- CELib.ServerInfo()
  - Récupère les infos du serveur 

`PrintTable(CELib.ServerInfo())`

![](https://i.gyazo.com/423d8cd8a423be3c2f8221affec74cc8.png)

- CELib.GetDateTime()
  - Récupère le temps et la date IRL

`print(CELib.GetDateTime())`

![](https://i.gyazo.com/db53d9bb795ce5f20be2f137405e2234.png)

- CELib.GetMostRich()
  - Récupère le joueur le plus riche

`PrintTable(CELib.GetMostRich())`

![](https://i.gyazo.com/157bab66b623d1e3df48a63e302f28fc.png)

- CELib.GetMostPoor()
  - Récupère le joueur le plus pauvre

`PrintTable(CELib.GetMostPoor())`

![](https://i.gyazo.com/157bab66b623d1e3df48a63e302f28fc.png)

- CELib.GetAllFontAwesomeIcon()
  - Récupère toutes les icons de font awesome

`PrintTable(GetAllFontAwesomeIcon())`

- CELib.GetPlayerBySteamID(stid)
  - Récupère le nomrp de la personne selon son steamid

`print(CELib.GetPlayerBySteamID("STEAM_0:0:123891544")`

![](https://i.gyazo.com/30940675430c71ae2449e9df983f3299.png)

- CELib.GetPlayerBySteamID64(stid)
  - Récupère le nomrp de la personne selon son steamid64

`print(CELib.GetPlayerBySteamID64("76561198208048816")`

![](https://i.gyazo.com/30940675430c71ae2449e9df983f3299.png)

- CELib.GetAdvancedPlayerGetAll()
  - Récupère toutes les informations concernant les joueurs

`PrintTable(CELib.GetAdvancedPlayerGetAll()`

![](https://i.gyazo.com/6da3e8bb59d97ee16fa76e605e38e391.png)

- CELib.WhoPlayerLook()
  - Récupère le nom du joueur regardé par le client

`print(CELib.WhoPlayerLook())`

![](https://i.gyazo.com/4b88a4dd89add71f2967ea8661e9c667.png)

- CELib.GetPos(ply)
  - Prend toutes les informations concernant la position du joueur

`PrintTable(CELib.GetPos(ply))`

![](https://i.gyazo.com/cfd943a8d9b8fc10082796dc49075b1a.png)

- CELib.GetSpeed(ply)
  - Print la vitesse du client

`PrintTable(CELib.GetSpeed(ply))`

![](https://i.gyazo.com/ac536e54bac6dddb33ced2d99339bf22.png)


# ## VGUI

- local panel= vgui.Create("CELib.Frame")
  - Crée un frame

   - local panel= vgui.Create("CELib.Frame")
       - panel:SetTitle( "CELib - SuperFrame" )
       - panel:SetShadowFrame(false)
       - panel:SetSize(700,250)
       - panel:MakePopup()
       - panel:Center()

![](https://i.gyazo.com/937d5312c9d3375b8b7f322b25a527dd.png)

- local button = vgui.Create("CELib.Button", parent)
  - Crée un frame
   - local panel= vgui.Create("CELib.Frame")
     - button:SetPos(10,50)
     - button:SetText( "Txt de teste" )
     - button:SetSize(200,50)

- local color = vgui.Create("CELib.ColorPicker",parent)
  - Crée un ColorPicker
      - color:SetPos(90,150)
      - color:SetSize(300,300)


![](https://i.gyazo.com/bcf79ce18d7b2bacda817cac149aa4e0.gif)

- local combo = vgui.Create("CELib.Combobox",parent)
  - Crée un ColorPicker
      - combo:SetPos(145,120)
      - combo:SetSize(200,25)
      - combo:SetValue( "Test-CELIB" )
      - combo:AddChoice("TEST - CHOICE 1")
      - combo:AddChoice("TEST - CHOICE 2")
      - combo:AddChoice("TEST - CHOICE 3")
      - combo.OnSelect = function( self, index, value )
          - print( value .." was selected at index " .. index )
      - end


![](https://i.gyazo.com/e259b63607f3736ab801b7190cec6786.gif)

- local checkbox = vgui.Create("CELib.CheckBox",parent)
  - Crée un CheckBox
      - checkbox:SetPos(125,125)
      - checkbox:SetValue( false )
      - checkbox:SetCheckColor(Color(255,255,255))


![](https://i.gyazo.com/a111f4305fb05be56cf36b95aa65ed95.gif)


# ## Facilitation du développement
 - CELib.DownloadMaterialURL(...)
   - Permet de télécharger côté client un material et le stocké dans un fichier

 - CELib.IsDownloadMatURL(...)
   - Vérification du téléchargement du materials

 - CELib.RemoveDownloadedMatURL(...)
   - Supprime le materials et le fichier des dossiers du client

 - CELib.GetTextSize(texte, police)
   - Permet de prendre la longueur du texte






