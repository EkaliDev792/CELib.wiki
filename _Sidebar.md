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

![](https://i.gyazo.com/03c284655dddc678cbbbe9e6d986f805.gif)

