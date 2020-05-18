# Tato aplikace je pod licencí CC (Creative Commons license) s odkazem na licenci níže

# Uživatelský návod
1.	Instalace mobilní aplikace Kivy Launcher z https://play.google.com/store/apps/details?id=org.kivy.pygame 
2.	V mobilním zařízení vytvořte složku s názvem „kivy“ do rootu uložiště. Viz. Obrázek Root zařízení v kapitole 8
3.	Z Gitového uložiště si stáhněte jednotlivé verze MoCy a vložte do vytvořené složky https://github.com/koudelkaMatej/MoCa---Czech-Version
4.	Spusťte aplikaci Kivy Launcher a vyberte krátkou nebo dlouhou verzi

![Výběr verze](https://github.com/koudelkaMatej/obrazky/blob/master/vyber.png)

5.	Vyplňte údaje o pacientovi a řiďte se instrukcemi před každou úlohou.
6.	Pro posun na další úlohu využijte tlačítka možnosti v levém horním rohu.
7.	Pokud instrukce píše „TENTO TEST ZPRACOVÁVÁ TESTUJÍCÍ!!!“ předejte zařízení doktorovi, který po úloze rovnou udělí body. Body přidá pomocí menu možnosti. Ostatní body může přidělit až po skončení testu. Doktor nebo pacient může spustit hlasovou zprávu pomocí ikony repráčku, aby nemusel číst.

8.	Poslední stránka slouží jako upozornění pro předání doktorovi, který poté může dát možnosti a další test pro hodnocení testu od začátku.

9.	Výsledky exportů se ukládají do složky „výsledky“ v rootu zařízení. Viz. Obrázek níže

![Root zařízení](https://github.com/koudelkaMatej/obrazky/blob/master/rootBP.png)

10.	Výsledky se ukládají podle zvolené verze do podsložek KV a DV
11.	Výsledek se ukládá jako CSV soubor, který lze otevřít v tabulkovém editoru či lze jinak zpracovat. Dále se zde ukládají obrázky (screenshoty) některých úloh (např. kreslení).
 
# Nastavení vývojového prostředí

V linuxech je potřeba otevřít terminál a nainstalovat si programovací jazyk python pomocí příkazu.
_sudo apt-get install python_
Dále nainstalovat editor např. PyCharm, Visual Studio Code, Android studio atd. V našem případě VS Code, jelikož lze spouštět kód přímo v editoru.
Po spuštění je potřeba zaškrtnout podporu pro Python

![](https://github.com/koudelkaMatej/obrazky/blob/master/1.png)

Dále File --> Otevřít složku a vybrat složku s úlohou.
Kliknout a otevřít main.py a kdekoli kliknout pravým  Run Python file in Terminal.

![](https://github.com/koudelkaMatej/obrazky/blob/master/2.png)

Důležité je mít vpravo nahoře Python a vlevo dole Python ve verzi 2.7.*

![](https://github.com/koudelkaMatej/obrazky/blob/master/3.png)

Updatujeme pip v terminálovém okně
`_python -m pip install --upgrade pip_`

Instalace Kivy (novější verze nejdou kvůli podpoře Python2
`python -m pip install kivy==1.10.1`

Instalace kivy neobsahuje knihovny, proto je nainstalujeme pomocí tohoto příkazu
_**_sudo apt-get install -y \_**_
    _**_python-pip \_**_
    _**_build-essential \_**_
    _**_git \_**_
    _**_python \_**_
    _**_python-dev \_**_
    _**_ffmpeg \_**_
    _**_libsdl2-dev \_**_
    _**_libsdl2-image-dev \_**_
    _**_libsdl2-mixer-dev \_**_
    _**_libsdl2-ttf-dev \_**_
    _**_libportmidi-dev \_**_
    _**_libswscale-dev \_**_
    _**_libavformat-dev \_**_
    _**_libavcodec-dev \_**_
    _**_zlib1g-dev_**_

A podporu pro práci se zvukem
_**_sudo apt-get install -y \_**_
   _**_libgstreamer1.0 \_**_
   _**_gstreamer1.0-plugins-base \_**_
   _**_gstreamer1.0-plugins-good _**_

Pro spuštění v editoru je nutno připsat příkaz do main.py
`Import kivy`

Dále je nutné přepsat cestu uložení do jakékoli složky v PC v main.py.
Nyní již stačí kliknout pravým tlačítkem do okna editoru a dát Run Python File from terminal. 

Pokud tento návod nebude fungovat zde je odkaz na oficiální stránky kivy, kde je více způsobu než jen tento.
[Odkaz na Kivy ORG](https://kivy.org/doc/stable-1.10.1/installation/installation-linux.html)
