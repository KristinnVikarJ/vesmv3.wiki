# 3.1
    1.
        i. Character LCD er helst notað til þess að sýna texta en Graphical LCD er helst notað til að sýna myndir og texta.
        ii. RS pinninn er notaður til að láta vita hvernig upplýsingar er verið að senda, t.d. texti eða command byte
        iii. RW pinninn er notaður til að skilgreina hvort það sé verið að skrifa texta eða lesa texta frá LCDinu
        iv. Það er hægt að birta 32 stafi samtals, 2 línur af 16 stöfum.
        v. þegar það eru notaðir 4 pinnar er verið að skrifa í 4 bit mode, það þarf að hafa kveikt á sér bitunum til að velja staf. í 4 bit mode eru skrifaðir 4 bitar í einu, svo það þarf að skrifa tvisvar.
    2.
        ```c
            #include <LiquidCrystal.h>
            LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

            void setup() {
                lcd.begin(16, 2);
                lcd.print("Kristinn");
                lcd.setCursor(0, 1);
                lcd.print("13 april.");
            }
        ```

# 3.2
    1. 
        i. stepper motor færist í skrefum vegna hönnunar, sem gerir það mjög gott fyrir nákvæmar hreyfingar.
        ii. servo motorar eru með byggt inn stjórnborð sem þarfnast merki frá microcontroller, flest servo hafa takmarkaða hreyfingu.
        iii. það er hægt að breyta um átt með því að svissa vírunum.
        iv. transistor er hlutur sem tekur current og amplifiar hann.
        v. PNP hefur mjög lítið N region en NPN hefur mjög lítið P region, svo PNP er einmitt öfugt við NPN.
    2.
        https://www.tinkercad.com/things/4YxZzkhDBHi
    3.
        i. Það er notað til þess að annaðhvort setja allt rafmagn eða ekkert í transistorinum, því PWM er annaðhvort on eða off.
        ii. viðnám er notað til þess að senda ekki ut allt of mikið rafmagn, transistor er notað því að motorinn þarf meira rafmagn heldur en portið á arduinoinu getur gefið út og diode er notaður til að passa að ekkert öfugt afl kemur til baka í tenginguni.
    
# 3.3
    1. https://www.tinkercad.com/things/3Lq7sGbud6f
    2. 
        i. Það er notað sem "quadruple high current half-H drivers"
        ii. L293 leyfir allt að 1 Amp á voltage frá 4.5V til 36V, en l293D leyfir í báðar áttir og getur 600mA frá 4.5V til 36V.
        iii. þetta sendir signal til að reversa eða ekki reversa á sér hraða.
        iv. þeir eru input power supply og high current power supply.
    3.
        i. Brushed motor er notað fyir ódýr og létt verkefni.
        ii. Brushless motor er notað þegar það þarf ekki að snúa í skrefum
        iii. Stepper motor er notað þegar það þarf að snúa nákvæmt