<h1 align="center"> Automatikus parkolóház használati útmutató </h1>

<p> Feladatunkban egy automatikus parkolóház működési mechanikáját dolgoztuk ki és szemléltetjük. <br> 
<h5> Az első menü </h5>
A program futtatásakor az elsőként felugró menüből ki tudjuk választani hogy egy új autó jöjjön vagy már egy meglévő autó hagyja el a parkolóházat. (6. – 7. – 8. kép)<br>
Az elhaladó autók közül azok, amelyek be szeretnének parkolni a parkolóházba, megállnak a sorompó előtt és annak függvényében, hogy a parkolóházban található-e szabad hely, illetve az adatbázisban az autók rendszáma szerepel-e, felnyílik vagy nem nyílik fel a sorompó. (1. kép) <br> Amennyiben a sorompó valamilyen oknál fogva zárva marad akkor az autó kénytelen tovább haladni és így is tesz. <br>
![Email](https://user-images.githubusercontent.com/88519301/148938860-771be7b0-0350-413d-b781-370361ee47eb.jpg)


<h5> A második menü </h5>
Ha a körülmények megfelelőek, akkor a sorompó felnyílása előtt lehetőségünk van egy menüből választani a következők közül: 
<br> -belépés <br> -regisztráció <br> -adatbázis megtekintése. (2. kép) <br><br> Értelem szerűen az adatbázis megtekintése opció kiválasztása után az eltárolt autók rendszámait és egyéb adatait valamint a tulajdonos adatait is meg tudjuk nézni. A regisztráció választása során fel tudjuk vinni az adatbázisba a saját autónk rendszámát és ez nagy mértékben megkönnyíti a belépési funkciót, hiszen ilyen módon a belépés során már egy előre definiált és fix helyünk van a parkolóházban. Nekünk elég csak megállni a sorompó előtt és ezután nekünk kell kiválasztani a helyet ahol el akarjuk tárolni az autónkat. Ezek mellett azt is kiíratjuk a 8x8-as LED kijelzőnkön, hogy sikeresen el tudtuk-e tárolni az aktuális autót vagy erre nem volt lehetőség valamilyen oknál fogva és az autónak tovább kellett haladnia. Ez esetben sikertelen feliratot jelenítünk meg a kijelzőnkön piros színnel. Sikeres tárolás esetén pedig zöld színnel a Sikeres feliratot jelenítjük meg. (3. kép) <br> 
<h5>Megtelt parkolóház esetén </h5>
Ha a parkolóházban nincs több hely de új autót akarunk elhelyezni akkor ki kell választanunk egy már meglévő autót és el kell hagynia a parkolóházat. (4. kép) <br>  
Távozás során az autó tulajdonosa a sorompónál kap egy e-mailt hogy mekkora összeget vontak le a számlájáról. (5. kép)<br>
A sorompónk színe egy vízszintes piros vonal amely középen felnyílik az autó belépése során. A parkolóházban a parkolókat fehér kordonnal választjuk el, amik a kijelzőn két darab kockát foglalnak el és a sárga színek jelzik a szabad helyeket ahova el tudjuk helyezni autóinkat majd az elhelyezés után a sárga szín pirossá válik azaz foglalt lesz. Fellelhető egy kétszer kettes sötétkék négyzet ami azt szemlélteti hogy a szenzorok tönkrementek és ezért ide értelem szerűen nem tud autó parkolni.  
Van egy harmadlagos menünk is amely segítségével ki tudunk lépni a programból azaz a program futtatása leáll. <br>
<h5> Használt szerverek</h5>
Az adatbázisunk egy MySql szerver és ebben tárolunk információkat pl.: ID,név,rendszám,bankkártya. Az E-mail megvalósítása pedig egy SMTP szerver amely segítségével levelet tudunk küldeni az autó tulajdonosának.</p>


