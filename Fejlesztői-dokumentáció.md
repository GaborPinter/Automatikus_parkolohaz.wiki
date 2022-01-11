<h1 align="center"> Automatikus parkolóház fejlesztői dokumentáció </h1>

Egy Raspberry pi sense HAT szenzorral és egy Raspberry pi 3b+ alaplappal viteleztük ki a projektünket. <br> <br>
Raspberry pi 3b+ specifikációk :
-	CPU : Broadcom, Cortex-A53 64-bit , 1.4 GHz
-	Memória : 1 GB SDRAM
-	USB : 4 x USB 2.0
-	HDMI kimenet
-	SD kártya támogatás

Thonny pyhton IDE software - t használtuk a programunk megírására.<br><br>
Automatikus parkolóházunkat úgy terveztük hogy élethű és életszerű legyen ami azt jelenti hogy a gyakorlatban is megfelelően lehet alkalmazni valós autók eltárolása és mozgatása céljából. Az elkészítés során a főbb problémák amikbe ütköztünk az Sql adatbázis összekapcsolása a programmal, a kiválasztott autó jelölése, illetve a pixelek megfelelő időben való felvillanásának megoldása volt. Ezeket hosszadalmas gondolkodás után úgy oldottuk meg hogy adott parancsokat alkalmaztunk. 
<h3>Sleep metódus: </h3>
A pixelek megfelelő időben való felvillanását azaz az autók mozgatását a Sleep() metódussal oldottuk meg ami vár egy értéket hogy mennyit várjon a program a felvillanás előtt. A Sleep() metódust a Time nevű belső könyvtárból importáltuk. A kiválasztott autó jelölésénél azt kellett megoldani hogy az adott öt helyre tudjon csak beállni az autó illetve oda már ne tudjon állni ahol állnak. Végül de nem utolsó sorban az adatbázisunkat úgy kapcsoltuk össze a programunkkal hogy először letöltöttük a mariadb-t aztán létrehoztunk egy fiókot aminek adtunk egy admin jogosultságot hogy hozzáférjünk minden szükséges adathoz. Ezután már csak a helyes Sql parancsokat kellett megírni és elmenteni egy tömbbe. 

<h3> Használt szerverek</h3>
Az adatbázisunk egy MySql szerver és ebben tárolunk információkat pl.: ID,név,rendszám,bankkártya. 
      
    sql = 'SELECT rendszam FROM autok'
    create_cursor.execute(sql)
    eredmeny = create_cursor.fetchall()
    bejelentkezes = [i[0] for i in eredmeny]

Az E-mail megvalósítása pedig egy SMTP szerver amely segítségével levelet tudunk küldeni az autó tulajdonosának.

    emailcim = input("Az email cím formátuma: abcd@gmail.com\nA parkoló elhagyásához adja meg az email címét: ")
    szamocska = random.choice(ar)
    server = smtplib.SMTP('smtp.gmail.com',587)
    server.starttls()
    server.login("parkolohaz2022@gmail.com", "123456Qw")
    msg = "A bankszámlájáról " +str(szamocska)+"Ft került levonásra. Köszönjük, hogy nálunk parkolt."
    server.sendmail("parkolohaz2022@gmail.com", emailcim,msg.encode("utf-8"))
    server.quit()

<img src="https://user-images.githubusercontent.com/88519301/148939531-e8189d6f-8cd2-465d-9796-f706be7c3d01.jpg"  width="290" height="300">
<img src="https://user-images.githubusercontent.com/88519301/148939531-e8189d6f-8cd2-465d-9796-f706be7c3d01.jpg"  width="290" height="300">
<img src="https://user-images.githubusercontent.com/88519301/148939531-e8189d6f-8cd2-465d-9796-f706be7c3d01.jpg"  width="290" height="300">
<img src="https://user-images.githubusercontent.com/88519301/148939531-e8189d6f-8cd2-465d-9796-f706be7c3d01.jpg"  width="290" height="300">