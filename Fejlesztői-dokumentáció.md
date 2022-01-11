<h1 align="center"> Automatikus parkolóház fejlesztői dokumentáció </h1>

Egy Raspberry pi sense HAT szenzorral és egy Raspberry pi 3b+ alaplappal viteleztük ki a projektünket. <br> <br>
Raspberry pi 3b+ specifikációk :
-	CPU : Broadcom, Cortex-A53 64-bit , 1.4 GHz
-	Memória : 1 GB SDRAM
-	USB : 4 x USB 2.0
-	HDMI kimenet
-	SD kártya támogatás

Thonny pyhton IDE software - t használtuk a programunk megírására.
Automatikus parkolóházunkat úgy terveztük hogy élethű és életszerű legyen ami azt jelenti hogy a gyakorlatban is megfelelően lehet alkalmazni valós autók eltárolása és mozgatása céljából. Az elkészítés során a főbb problémák amikbe ütköztünk az Sql adatbázis összekapcsolása a programmal, a kiválasztott autó jelölése, illetve a pixelek megfelelő időben való felvillanásának megoldása volt. Ezeket hosszadalmas gondolkodás után úgy oldottuk meg hogy adott parancsokat alkalmaztunk. 