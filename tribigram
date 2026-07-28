import re
import time
import math
import random
from collections import Counter, defaultdict

# -------------- Counter() initialization starts
bad_sentences = Counter()
frequencies = Counter()
frequencies_inc = Counter()
master_correct_counts = Counter()
master_correct_bigrams = Counter()
master_bigrams = Counter()
master_trigrams = Counter()
# --------------- Counter() initialization ends

# -------------- DATASET STARTS
correct_dataset = [


"siknu =an ka somo ki p ne ruwe ne kus",
"i= ka opiwki sekor i= ye korka",
"nina pa kor a= tura wa",
"akusu soyne wa ek wa",
"to piskan ta inaw ka a= roski wa oka ruwe ne",
"sorekusu hemtomaniwa konto a= enonnoytak wa ne noyne",
"kiyanne kur tan Iskar putu ta an",
"okkayo hekaci ka poronno a= kor pe ne kusu",
"coypep hene a= eywanke p hene sutketusi omare omare wa",
"ray =an kusu ne yakka a= i= rayke kusu ne yakka",
"a= wenhuraha ka kamuy'utar ne yakka usitomare wa",
"nani mukka neno a= sirkooterke wa isam pe ne yak a= ye p",
"inne =an wa arki =an h_ine ritur_ ta rewsi =an pa ruwe ne h_ine ora",
"sekor hawean =an kor orano ki ruwe anak ene an h_i",
"eci= okake ta suke =an wa a= ipere yak yaykotuyasi kusu",
"ineapkusun yuptek menoko ne wa siran y_a ka a= eramiskari",
"epunkine p an anan w_a",
"orano nen poka a= kar wa a= siknure rusuy kus",
"pet or_ ta irama  pet or_ ta cepkoyki =an yakka",
"paye =an orano sorekusu a= acautari cis kor i= koonkami pa ruwe ne hine",
"orano arpa =an ayne Yupet ta kotan or_ ta arpa =an akusu",
"atusa cironnup e= ne ruwe ne",
"kamuy he ne ya",
"kinakar =an w_a a= e kor",
"suke =an w_a a= ipere akusu",
"arpa =an a arpa =an a kusu",
"ar suy ne suy nay poro wa cepkoyki =an kusu ora arpa =an",
"a= sapa sirka ta a= anu kor hinak un hekaci cis haw a= nu wa kusu",
"kasi a= ohasituypa hine ora konto suke =an wa",
"orano mintar or ka mun sak no pirkano an =an kuni ne cise okari muni a= kar",
"sekor a= ona  a= unu i= ye kor patek oka =an korka",
"su or a= o h_ine a= e pakno a= omare hine a= supa hine",
"hoski ek ay  a= siyokakuste",
"ney ta ka a= nukar nankor sekor yaynu =an",
"a= hokuhu po anakne eyaykopuntek",
"pet turasi paye =an h_ine",
"a= un cise ta",
"nina ne ya suke ne ya wakkata ne ya ki p",
"kane iki kor",
"utari inne p",
"atuy noski pakno wakka rikin ruwe ne akusu",
"nep kusu omanan =an pe ne ya ka a= ye somo ki yak",
"orano i= kohepenpenu pa kor orano an =an wa",
"a= ekasihi a= koyairayke wa",
"ki akusu  ki p ne kusu",
"atuy sikno wakka rikin ruwe ne",
"sekor hawean kor",
"kuneywa an h_i kusu orano",
"sekor ne oro ta rewsi =an okkaypo hawean pe ne a p",
"orowa mus kamuy a= nomi sekor",
"sorekusu oripak pa h_ikeka",
"nep a= e rusuy nep a= kor_ rusuy somo ki no oka =an ruwe ne",
"hi ora okake an y_akne kotan a= nuyeotke ruwe ne hine orano",
"sekor hawean wa kusu",
"ukoekutkor",
"ney wa ka na a= kor son utar_ nukar hine",
"nep kar yakka eaykap ne yak ye a= macihi ki wa",
"rapokke poro a= yupi ka sinna an",
"ruyanpe an wa nay poro kor orano",
"tane a= siwtoutari ka onne wa isam pa yak a= ye h_ike ka",
"tusir or_ ta paye =an h_ine orano",
"wa ipor ka sak no",
"a= sautari ka yayramekotpa sinna sinna oka =an",
"ekimne ki kor",
"atuy enka ta oka  oka =an pe ne h_ike",
"nep a= ri wa a= kar siri isam no nep ne yakka kosmat ne yakka ki",
"orano a= tasiro ani kiotuye =an wa",
"a= poutari sinrit or un i= nurappa yakka",
"Penanpe pis ta san h_ine ciyehe turi a turi a akus",
"nen i= epakasnu ka somo ki korka",
"cip yanke hine cip sirkote hine",
"sekor yaynu =an pa kusu",
"sekor kane sorekus ",
"a= yuputari kor kuca or_ ta arki =an pa orano sorekusu ukewehomsu pa",
"okkaypo ka utarpake soy ta an",
"ape sam ta arpa =an ka a= sitoma p orano",
"sekor hawean h_i kusu orano",
"sekor hawoka sonno ki",
"sekor kane hawean a= onaha ki wa",
"sekor hawean kor",
"tap ne kane Yupet putu wa  un utar topattumi pa wa",
"kasi mikemike kor san h_ine a= uk h_ike orano a= kosinninu wa an pe ne a p",


"ka honkor_ ruwe ne",
"siri ne sekor yaynu =an w_a",
"iruka oka =an kor a= saha tu suy re suy paraparak h_e ki hawe a= nu kor",
"usu an pe ne ruwe ne kuni a= ramu wa",
"rewsioka =an h_ine ora isimne a= utari utar i= tura wa",
"i= hekote ek orano i= koterke ayne ye p a= nu hine",
"humneani oari pa yak pirka",
"sekor hawean kor",
"oro nanu hi ka a= erampewtek",
"sekor hawean h_ine hawas h_ine",
"ora a= ossike ta an",
"cise kor kamuy ka a= kocaranke",
"an w_a ray pe ne yakun",
"Kusur sekor a= ye usi un aynu a= ne ruwe ne",
"sonno ka si poro cise eun pakno an ki otuye hine",
"tapne kane ne wa a= e= rayke kusu ne yak a= ye ruwe ne wa kusu",
"oka =an ayne",
"a= i= rayke ruwe ne korka",
"nep a= e rusuy ka nep a= kor_ rusuy ka somo ki ayne poro =an",
"a= poho ka isam wa somo ipe =an sinne kunak",
"oro un ahun =an akusu",
"a= uni ta arki =an h_ine ahun =an akusu",


"suy nea a= resu cape ne a p suy hoyupu siri a= nukar h_i kusu",
"oraun isimne payeoka pa ruwe ne akusu",
"a= kor son",
"sorekus a= poutari ka rupne pa pakno hi orano",
"sekor_ nea cisekonnispa i= kowepekennu",
"a= i= maketa wa",
"u otke kane",
"a= mippoutari kar pe ka a= e kor an =an ayne",
"usa eci= i= cotca wa eci= i= hopunpare eci= i= kore p ne",
"ren pakno ne",
"asinuma ka pokor =an wa",
"a= easirkar wa pirkano a= kar wa",
"a= tura wa kanto or un arpa =an w_a",
"ineapkusun paroaskay wa hawean y_a ka a= eramiskari",
"tane onne =an pa siri ene an h_i ne kus_",
"a= saha ne kur",
"kosneno a= se hine kimun =an yak a= ye p ne kus ki hine oraun",
"sineanpeta a= ekasihi hopuni ka somo ki no",
"a= onaha a= erampokiwen korka",
"ora a= utari utar sake kor kor Iskar emko kor_ nispa eun sinnurappa pa",
"aynu nimara ukoparaparak kor",
"tewano anakne somo neno oka wen kewtum a= kor kus ne",
"sekor hawoka kor konto sinen a= ne i= ipere pa wa ora",
"ene iki wa an siri nukar pa yak pirka",
"coypep ne ya a= onaha nuwe koan",
"tomot yakka nen ka kar ka somo ki ne p ne kus_",
"sekor hawean =an ka somo ki no",
"a= poho po nu koan sorekusu ki wa",
"a= kor matkaci tekehe a= sirkoetaye wa",
"hure rek tanne rek rerar kasi seske kane an siporo aynu ahun hine",
"sekor hawean kor soyne h_ine pis ta san h_ine",
"a= reska wa an ruwe ne",
"sekor hawean =an",
"an ruwe ne wa",
"sikaosomare rusuy pe an'",
"menoko sinep soyne wa",
"sekor kotankonnispa hawean kor ki hine ora",
"pirka a= ep a= ere kor okay =an ayne",

"earkinne eyaykopuntek kor a= sikehe pita hine etuhu karkar kor",
"sekor a= yuputari haweoka kor",
"kami anakne niska pa p ne kusu",
"sekor kane hawean h_i kusu",
"neno eci= iki wa eci= i= kore",
"ki akusu",
"e= pon wa kusu a= ye ka somo ki no an =an a p",
"nep pirka pi an ruwe ka somo ne",
"a= uni ta arki =an korka",
"ki akusu kotan kor kur  ene hawean h_i ",
"kim ta cisekar =an wa oro ta",
"sorekusu kem sawot pe ka oka tumi sawot pe ka oka",
"asinuma anakne sama ta arpa =an ka somo ki orano",
"sineanta esoyne humas h_ine a= unu soyene akusu",
"sorekusu nep a= sitoma nep a= kor_ rusuy ka somo ki no",
"sekor e= unuhu hawean kor inawcipa e= kohokuste hine e= anu p",
"po ka a= sak pe ne kus_",
"a= ekasi tapne tapne itak wa i= hoppa ruwe ne sekor e= itak kusu ne na",
"sake a= kor kor Yupet emko un a= hekote nispa iaskeuk wa ikutaspa utar arki kusu",
"sekor hawean =an kor ki yakka",
"orano a= kor ekasi onkami a onkami a",
"iruka ne kor",
"makanak ne hine ene ne ruwe an h_i an sekor yaynu =an",
"hopuni =an h_ine ape sam ta ek =an h_ine mono a =an",
"oraun sinen a= ne a wa a= yupi tura siknu =an ka eyaykatuwen wa",
"ekimne =an wa a= pirkakar pe a= kar wa a= aca a= ere rusuy kusu ekimne =an wa",
"turepta =an kusu cip ani paye =an",
"tap ne kane a= saha hawean ruwe ne",
"suy tususke =an kor arpa =an",
"pirka cise kar pa a= utari ki hine orano",
"sekor haweoka kor ki hikeka a= nu hawe ka isam",
"usa okay pe a= kar wa ani a= parkoinunnunte ayne",
"pon a= matnepoho paro osuke p ne na",
"kotan enkor_ ta kotan kim ta ki hine arpa =an ruwe ne a p",
"a= nukar kor",
"sekor hawean =an akus_ a= i= nukare ruwe ne akusu",
"w_a inkar =an akusu",
"iwak =an orano a= kor pon_ seta i= sam euneun",



#SECOND PART
"karinpa pon ku  kor ki ki wa ",
"a= un cisehe",
"episne e= yuputari os sap =an pe ne na",
"karip a= kar wa ne wa",
"arpa =an ranke p ne korka",
"po ka kor siri a= saha nukar kor",
"e= yupihiutar nisatta arki nankor na",
"e= akutari e= mataki pirkano e= resu wa i= okake supuya eci= otte yak pirka na",
"oraun a= acautari e kuni p anakne sorekus ekimne =an wa",
"u yaoraypa",
"aynu ewtanne wa ne yakne",
"sorekusu nispa an usi ne",
"neun ne yakka a= yupi turano ukoyki =an oasi ruwe ne kusu",
"hemanta a= eokok hi kusu",
"sekor itak =an akusu",
"hoski i= koonkami",
"asinuma ka itura =an h_ine paye =an _hine",
"makanak ne ya",
"a= yupihi ene hawean h_i",
"orano konto oka =an ruwe ne a p suy wentarap =an akus suy",
"inumpe ka peka un",
"i kusu sap",
"ek h_ine i= tukari ta mono a hine",
"konto humne an ta oka =an wa po kopan pa kusu",
"makan a= rayke ki p a= unu eun a= se",
"toykohepututpa hine oka ruwe ne akus esoyne humas",
"cepkoyki =an wa cep a= rura a a= rura a kor a= unuhu satke wa",
"hoka unno kirpu orasitomne hine siran ruwe ne h_i kusu",
"a= enkasike",
"arki =an ne ancikari a= utari a= epotara wen ruy wen ruy kus sap =an akusu",
"a= kor huci utar erankarap pa ruwe ne hine ora",
"ne yak easir",
"nay poro ru an pe mom wa pet or oahun ru somo ne",
"sekor kotan kor kur pawetenke",
"sonno ka ren pakno hepunpa pa ka somo ki no hepokiki wa oka rok ayne",
"tapne kane ne ruwe ne",
"unu utar ka unuhu kasi a= ose kor orano oka =an kor",
"soy ta soyne =an wa hekattar_ tura sinot ka a= i= kokopan wa cise or_ ta patek",
"tanpe kusu  a= eyaynita ",
"siknu ka a= eaykap wa",
"aynu nimara Iskar emko kor_ nispa eun nea nispa kor pa p opitta rura pa ora",
"a= uni un ape nipek maknatara hine siran h_ine",
"a= saha ka ihoppa korka",
"sinen ne an hekaci a= ne wa an =an korka",
"rep ne ni tekehe an cikuni",
"a= hekote a= onaha sorekusu eyaykopuntek",
"sine ancikar ki ruwe ne akusu a= ekasi ene hawean h_i",
"puyarsikrap ta an =an w_a rek =an akusu",
"kotan kor kur soyke ta arpa =an na",
"aynu okay pe ne an wa",
"a= e= kay h_ine sinot =an nay turasi ki kor oka =an a an =an a p",
"a= kor huci a= kor ekasi earkinne i= omap wa",
"a= kocaranke a",
"a= tura wa arki =an wa",
"a= i= rura wa ek =an pe ne kusu",
"somo eikasuy no easurani ruwe ne p",
"soy ta siketoknawa a= eramiskari kur tun arki wa okay ruwe ne",
"orano turano an =an ruwe ne korka",
"a= racitkere ruwe ne akusu",
"arka somo ki no okay ruwe ne korka",
"a= saha poro a= yupi kusa h_i orano paye =an",
"kor wa an pe ne kus",
"kor pa petaru or_ ta ne aynu utai"
"kikir_ rek haw neno ki h_i kusu",
"isimne sorekusu kotan epitta apkas =an hine",
" ta pakno ne kor",
"sorekus_ a= eci= epunkine yakne nep eci= sitoma ka somo ki",
"asinuma anakne",
"asinuma ka poro =an h_ine pirka okkaypo hinak wa ek pe a= ewtanne",
"sintoko patci ka a= kouk utar anakne",
"a= eyairayke wa sekor itak =an akusu",
"hekoopi asinuma ka a= aca eyramante p utar i= epakasnu wa",
"eci= epirka nankor kus ne na",
"re aynu sorekus usa wen kamuy e= kononnoytak wa",
"ewonne a ewonne a hine nanuhu ka pirpa",
"ani ki kor_",
"pirka amip kar wa i= mire pa",
"a= kor katkemat siknu wa an a ciki",
"nep a= e rusuy nep a= kor_ rusuy ka somo ki no oka =an",
"sekor hawoka kor",
"Tokapci emko ta paye =an a p hoyupu wa paye pa hine",
"rapokke nea a= poho poro wa",
"ne matnepo isam yakun",
"w_a siknu =an wa inkar =an",
"nepenepo keraan w_a",
"sekor hawean =an akus ene h_awean h_i",
"a= ekasihi suke wa i= ipere kor",
"kamuy arki hum",
"a= teke ane kem ruwe kem omare h_i kusu",
"sekor hawean ruwe ne akusu",
"ene ikipa =an h_i ka isam pe ne kus",
"a= uhuyka pa wa cise a= kouhuyka pa",
"sine to mosir okari apkas nispa a= ne hine an =an akusu",
"e= ekirus ka somo ki wa kusu",
"na ar suy ne ye wa i= nure",
"arpa =an rusuy pe ne kusu a= tura hine arpa =an h_ine",
"sorekus cikoykip kamuy ne a korka",
"yuk ka kamuy ka nuwe e= koan sorekusu ki nankor kusu",
"os suy nea hemanta ciraekatta hine ran ruwe ne akus_",
"soyne nea pon menoko ki akus",
"unuhu oro ta arpa wa",
"ruyno san =an kor kuca cise an",
"u sineanto",

"konto honkor =an h_ine an =an pe ne a p",
"pon oni sanke wa i= nukare yakne",
"etakasure a= sa a= pirkakor",
"sekor konto ona ne a= ye kunak ye p ne kus",
"sonno keraan w_a",
"sorekus_ aynu sake",
"aynu anak tap neno tap neno iki pa p ne na",
"topattumi patek ki wa eyayparoyki pa kor okay pa p ne a p i= siren pa",
"kuneywa hopunpa =an akus konto ipe hine orano",
"usinna usinna cise a= kar wa",
"mosir kor huci ka a= kocaranke a ",
"a= kor huci ne yakka etuhu karkar kor ipe oka an",
"ek wa hotke yakun",
"kunne tere wa okay akusu sirkunne akusu",
"a= onautari nu hawe ka isam",
"a= kor huci a= kor ekasi uyna wa ne kuni a= ramu kusu",
"ika nep ka siknu wa oka wa sekor yaynu pa wa arki pa hawe ne katu anak ene an h_i",
"cip or a= omare wa orowa",
"ruwe ne hine oraun iteki iramante =an no nani iwak =an kunak a= ona ye p ne kus",
"oripak tura a= pita  apa a= maka wa ahun =an wa suke =an wa ipe =an ruwe ne kus_",
"ruwe ne korka",
" tan ukuran sine ancikar",
"e= yupihi ka wa retar pone takup",
"ape huci kamuy katkemat",
"sorekusu a= kor son",
"sineanta a= kor ekasi utar ekimne hine ora",
"poniwne p a= ne p",
"tokap an kor a= yupi etoko a= oyki",
"a= oyamokte kor kotanopes =an h_ine",
"a= uni ta arki =an ruwe ne h_ine ora",
"ne rapokkehe ponno sikrapparappa =an h_e ki akusu",
"iteki a= esina no a= ye yak pirka",
"nep nep e= kor pon_ seta ni ka un e= hemesure",
"cise tumam or peka ki kor oka =an ruwe ne a p",
"samam ni corpok a= omare ruwe ne a p",
"sorekusu i= kosunke wa somo neno an no arpa a yakun",
"a= matnepo ne yakka pirka katu neno an wa",
"e= tura wa e= nukare wa e= hosipi e= etoko un",
"sumawne =an ki p ne korka ",
"kusu a= kor huci itak a itak a",
"ora konto kotan pa un kur oro ta sorekusu a= tasiro a= etamtarara horipi =an kor",
"opitta cise ",
"sorekusu a= saha a= pirkakor kor ki ora",
"a= saha osisoun cis kor an ruwe ne kusu",
"ni ne yakka poronno a= uekarire hine ora",
"wenkurkoturse =an kus",
"hempara hempara sikopayeoka kor ki ayne",
" sekor itak =an kor",
"ne cep anakne",
"sukup kur anak nen ne yakka uehosi ka somo ne yakka",
"sorekus pakno nispa isam nispa a= kor son ne wa",
"yayka  yaynankapirpa hine ora",
"sinep poka asinuma ka a= rayke rusuy",
"ne wa an pe e= ekirus wa",
"ora nupuri kor kamuy oripak kamuy kamuy a= ona eun asuru arpare wa",
"sorekusu ora easir a= yuputari ka pokor a= saha ka pokor wa oka =an ruwe ne",


"enune ki na",
"pis peka arki pa hine oka =an a",
"esoyne a= osura wa an na ",
"cis a cis a kor an ayne hopuni hine",
"emus ani sorekusu a= yupi utar kewehomsu ukewehomsu pa",
"putaha mesu",
"oraun ek =an akus upas ka ta nep ne kusu seta ru sitcininanina h_ine",
"sirpirka hine soyne =an akus_",
"sekor kane a= kor huci hawean",
"asinuma anak cise or_ ta an nepki a= ki kor",
"suy yayeynonnoitak =an wa",
"kemeyki ne yakka toyta ne yakka epakasnu",
"a= aca oro ta sap =an ruwe ne",
"tane sironuman kusu",
"korka asinuma ka tane onne =an wa",
"hosipi =an w_a",
"tu ani a= e= resu kor oka =an ruwe ne kusu",
"sekor yaynu =an w_a",
"a= eyaykopuntek ka ki kor",
"okay noyne siran korka",
"use utar sorekus ki",
"sekor kane hawas ruwe ne yak a= ye hine orano konto",
"ayay ciresu kusu ne kusu",
"a= sokar hoku",
"orano kemeyki patek a= ki p ne kus_ askay =an pe ne p",
"mippo kar pe ka a= e pakno siknu =an pa korka",
"e ka somo ki",
"kuneywa hopuni =an w_a",
"sekor wentarap =an h_i",
"a= ahunke ciki he pirka",
"a= yuputari kotan kor utar a= otuwaspa utar a= yuputari siren h_ine",
"arpa =an h_ine cise soy ta wenkur inkar a= esikkankari kor an =an akusu",
"pirka p poronno an",
"ora ika nen ka aynuhunara =an ciki aynu a= pa wa",
"sukup hontom ta a= uk wa kamuy or_ ta a= kor pe ne kus",
"e= macihi ekasnukar nankor",
"ora inka ",
"ne i= ka opiwki horkew kamuy utar anakne",
"ray =an yakka pirka korka iperusuy =an wa ipekoyaywennukar =an wa kusu",
"ora aynu opitta a= ronnu yakka yayapasakka a= ki p ne kusu",
"nen ne yakka kocaranke wa",
"ne wa an hat cise or wa",
"somo yayramekotpa hike yayramekotpa ora",
"siporo cise or_ ta ineapta nispa an usi ne wa siran y_a ka a= eramiskari",
"ora a= sautarihi ka asinuma ka ne a= turesihi ka ta apkas enitan pe ne kusu",
"sine apa ne sine utar_ ne ukar =an kor oka =an ayne",
"orano okake ta cis =an kor orano an =an",
"ene a= kar hi ka a= erampewtek pe ne kusu",
"ora a= ukoonkami kor sorekusu okkaypo nispa i= erampokiwen wa",
"a= onaha kor wa okay pe a= yupihi tun a= ne p ne kusu a= ukousaraye wa",
"sekor yaynu =an kor arpa =an ayne",
"a= sike a= kar h_ine iwak =an hine an =an ruwe ne orano",
"ene oka wen sampe kor pa p okake ta nen ka oka yakka wen kusu",
"orano a= resu pon a= poho ne wa kusu",
"orowa a= se wa san =an",
"ne kur a= ramu kur a= ruska kor",
"a= ekasihi upsor a= oahun w_a",
"tapne kane ne ruwe ne wa yaykewkor =an kaspa hene ki ka somo ki korka",


#NEXT PART

"karinpa pon ku  kor ki ki wa ",
"a= un cisehe",
"episne e= yuputari os sap =an pe ne na",
"karip a= kar wa ne wa",
"arpa =an ranke p ne korka",
"po ka kor siri a= saha nukar kor",
"e= yupihiutar nisatta arki nankor na",
"e= akutari e= mataki pirkano e= resu wa i= okake supuya eci= otte yak pirka na",
"oraun a= acautari e kuni p anakne sorekus ekimne =an wa",
"u yaoraypa",
"aynu ewtanne wa ne yakne",
"sorekusu nispa an usi ne",
"neun ne yakka a= yupi turano ukoyki =an oasi ruwe ne kusu",
"hemanta a= eokok hi kusu",
"sekor itak =an akusu",
"hoski i= koonkami",
"asinuma ka itura =an h_ine paye =an _hine",
"makanak ne ya",
"a= yupihi ene hawean h_i",
"orano konto oka =an ruwe ne a p suy wentarap =an akus suy",
"inumpe ka peka un",
"i kusu sap",
"ek h_ine i= tukari ta mono a hine",
"konto humne an ta oka =an wa po kopan pa kusu",
"makan a= rayke ki p a= unu eun a= se",
"toykohepututpa hine oka ruwe ne akus esoyne humas",
"cepkoyki =an wa cep a= rura a a= rura a kor a= unuhu satke wa",
"hoka unno kirpu orasitomne hine siran ruwe ne h_i kusu",
"a= enkasike",
"arki =an ne ancikari a= utari a= epotara wen ruy wen ruy kus sap =an akusu",
"a= kor huci utar erankarap pa ruwe ne hine ora",
"ne yak easir",
"nay poro ru an pe mom wa pet or oahun ru somo ne",
"sekor kotan kor kur pawetenke",
"sonno ka ren pakno hepunpa pa ka somo ki no hepokiki wa oka rok ayne",
"tapne kane ne ruwe ne",
"unu utar ka unuhu kasi a= ose kor orano oka =an kor",
"soy ta soyne =an wa hekattar_ tura sinot ka a= i= kokopan wa cise or_ ta patek",
"tanpe kusu  a= eyaynita ",
"siknu ka a= eaykap wa",
"aynu nimara Iskar emko kor_ nispa eun nea nispa kor pa p opitta rura pa ora",
"a= uni un ape nipek maknatara hine siran h_ine",
"a= saha ka ihoppa korka",
"sinen ne an hekaci a= ne wa an =an korka",
"rep ne ni tekehe an cikuni",
"a= hekote a= onaha sorekusu eyaykopuntek",
"sine ancikar ki ruwe ne akusu a= ekasi ene hawean h_i",
"puyarsikrap ta an =an w_a rek =an akusu",
"kotan kor kur soyke ta arpa =an na",
"aynu okay pe ne an wa",
"a= e= kay h_ine sinot =an nay turasi ki kor oka =an a an =an a p",
"a= kor huci a= kor ekasi earkinne i= omap wa",
"a= kocaranke a",
"a= tura wa arki =an wa",
"a= i= rura wa ek =an pe ne kusu",
"somo eikasuy no easurani ruwe ne p",
"soy ta siketoknawa a= eramiskari kur tun arki wa okay ruwe ne",
"orano turano an =an ruwe ne korka",
"a= racitkere ruwe ne akusu",
"arka somo ki no okay ruwe ne korka",
"a= saha poro a= yupi kusa h_i orano paye =an",
"kor wa an pe ne kus",
"kor pa petaru or_ ta ne aynu utai"
"kikir_ rek haw neno ki h_i kusu",
"isimne sorekusu kotan epitta apkas =an hine",
" ta pakno ne kor",
"sorekus_ a= eci= epunkine yakne nep eci= sitoma ka somo ki",
"asinuma anakne",
"asinuma ka poro =an h_ine pirka okkaypo hinak wa ek pe a= ewtanne",
"sintoko patci ka a= kouk utar anakne",
"a= eyairayke wa sekor itak =an akusu",
"hekoopi asinuma ka a= aca eyramante p utar i= epakasnu wa",
"eci= epirka nankor kus ne na",
"re aynu sorekus usa wen kamuy e= kononnoytak wa",
"ewonne a ewonne a hine nanuhu ka pirpa",
"ani ki kor_",
"pirka amip kar wa i= mire pa",
"a= kor katkemat siknu wa an a ciki",
"nep a= e rusuy nep a= kor_ rusuy ka somo ki no oka =an",
"sekor hawoka kor",
"Tokapci emko ta paye =an a p hoyupu wa paye pa hine",
"rapokke nea a= poho poro wa",
"ne matnepo isam yakun",
"w_a siknu =an wa inkar =an",
"nepenepo keraan w_a",
"sekor hawean =an akus ene h_awean h_i",
"a= ekasihi suke wa i= ipere kor",
"kamuy arki hum",
"a= teke ane kem ruwe kem omare h_i kusu",
"sekor hawean ruwe ne akusu",
"ene ikipa =an h_i ka isam pe ne kus",
"a= uhuyka pa wa cise a= kouhuyka pa",
"sine to mosir okari apkas nispa a= ne hine an =an akusu",
"e= ekirus ka somo ki wa kusu",
"na ar suy ne ye wa i= nure",
"arpa =an rusuy pe ne kusu a= tura hine arpa =an h_ine",
"sorekus cikoykip kamuy ne a korka",
"yuk ka kamuy ka nuwe e= koan sorekusu ki nankor kusu",
"os suy nea hemanta ciraekatta hine ran ruwe ne akus_",
"soyne nea pon menoko ki akus",
"unuhu oro ta arpa wa",
"ruyno san =an kor kuca cise an",
"u sineanto",
"konto honkor =an h_ine an =an pe ne a p",
"pon oni sanke wa i= nukare yakne",
"etakasure a= sa a= pirkakor",
"sekor konto ona ne a= ye kunak ye p ne kus",
"sonno keraan w_a",
"sorekus_ aynu sake",
"aynu anak tap neno tap neno iki pa p ne na",
"topattumi patek ki wa eyayparoyki pa kor okay pa p ne a p i= siren pa",
"kuneywa hopunpa =an akus konto ipe hine orano",
"usinna usinna cise a= kar wa",
"mosir kor huci ka a= kocaranke a ",
"a= kor huci ne yakka etuhu karkar kor ipe oka an",
"ek wa hotke yakun",
"kunne tere wa okay akusu sirkunne akusu",
"a= onautari nu hawe ka isam",
"a= kor huci a= kor ekasi uyna wa ne kuni a= ramu kusu",
"ika nep ka siknu wa oka wa sekor yaynu pa wa arki pa hawe ne katu anak ene an h_i",
"cip or a= omare wa orowa",
"ruwe ne hine oraun iteki iramante =an no nani iwak =an kunak a= ona ye p ne kus",
"oripak tura a= pita  apa a= maka wa ahun =an wa suke =an wa ipe =an ruwe ne kus_",
"ruwe ne korka",
" tan ukuran sine ancikar",
"e= yupihi ka wa retar pone takup",
"ape huci kamuy katkemat",
"sorekusu a= kor son",
"sineanta a= kor ekasi utar ekimne hine ora",
"poniwne p a= ne p",
"tokap an kor a= yupi etoko a= oyki",
"a= oyamokte kor kotanopes =an h_ine",
"a= uni ta arki =an ruwe ne h_ine ora",
"ne rapokkehe ponno sikrapparappa =an h_e ki akusu",
"iteki a= esina no a= ye yak pirka",
"nep nep e= kor pon_ seta ni ka un e= hemesure",
"cise tumam or peka ki kor oka =an ruwe ne a p",
"samam ni corpok a= omare ruwe ne a p",
"sorekusu i= kosunke wa somo neno an no arpa a yakun",
"a= matnepo ne yakka pirka katu neno an wa",
"e= tura wa e= nukare wa e= hosipi e= etoko un",
"sumawne =an ki p ne korka ",
"kusu a= kor huci itak a itak a",
"ora konto kotan pa un kur oro ta sorekusu a= tasiro a= etamtarara horipi =an kor",
"opitta cise ",
"sorekusu a= saha a= pirkakor kor ki ora",
"a= saha osisoun cis kor an ruwe ne kusu",
"ni ne yakka poronno a= uekarire hine ora",
"wenkurkoturse =an kus",
"hempara hempara sikopayeoka kor ki ayne",
" sekor itak =an kor",
"ne cep anakne",
"sukup kur anak nen ne yakka uehosi ka somo ne yakka",
"sorekus pakno nispa isam nispa a= kor son ne wa",
"yayka  yaynankapirpa hine ora",
"sinep poka asinuma ka a= rayke rusuy",
"ne wa an pe e= ekirus wa",
"ora nupuri kor kamuy oripak kamuy kamuy a= ona eun asuru arpare wa",
"sorekusu ora easir a= yuputari ka pokor a= saha ka pokor wa oka =an ruwe ne",
"enune ki na",
"pis peka arki pa hine oka =an a",
"esoyne a= osura wa an na ",
"cis a cis a kor an ayne hopuni hine",
"emus ani sorekusu a= yupi utar kewehomsu ukewehomsu pa",
"putaha mesu",
"oraun ek =an akus upas ka ta nep ne kusu seta ru sitcininanina h_ine",
"sirpirka hine soyne =an akus_",
"sekor kane a= kor huci hawean",
"asinuma anak cise or_ ta an nepki a= ki kor",
"suy yayeynonnoitak =an wa",
"kemeyki ne yakka toyta ne yakka epakasnu",
"a= aca oro ta sap =an ruwe ne",
"tane sironuman kusu",
"korka asinuma ka tane onne =an wa",
"hosipi =an w_a",
"tu ani a= e= resu kor oka =an ruwe ne kusu",
"sekor yaynu =an w_a",
"a= eyaykopuntek ka ki kor",
"okay noyne siran korka",
"use utar sorekus ki",
"sekor kane hawas ruwe ne yak a= ye hine orano konto",
"ayay ciresu kusu ne kusu",
"a= sokar hoku",
"orano kemeyki patek a= ki p ne kus_ askay =an pe ne p",
"mippo kar pe ka a= e pakno siknu =an pa korka",
"e ka somo ki",
"kuneywa hopuni =an w_a",
"sekor wentarap =an h_i",
"a= ahunke ciki he pirka",
"a= yuputari kotan kor utar a= otuwaspa utar a= yuputari siren h_ine",
"arpa =an h_ine cise soy ta wenkur inkar a= esikkankari kor an =an akusu",
"pirka p poronno an",
"ora ika nen ka aynuhunara =an ciki aynu a= pa wa",
"sukup hontom ta a= uk wa kamuy or_ ta a= kor pe ne kus",
"e= macihi ekasnukar nankor",
"ne i= ka opiwki horkew kamuy utar anakne",
"ray =an yakka pirka korka iperusuy =an wa ipekoyaywennukar =an wa kusu",
"ora aynu opitta a= ronnu yakka yayapasakka a= ki p ne kusu",
"nen ne yakka kocaranke wa",
"ne wa an hat cise or wa",
"somo yayramekotpa hike yayramekotpa ora",
"siporo cise or_ ta ineapta nispa an usi ne wa siran y_a ka a= eramiskari",
"ora a= sautarihi ka asinuma ka ne a= turesihi ka ta apkas enitan pe ne kusu",
"sine apa ne sine utar_ ne ukar =an kor oka =an ayne",
"orano okake ta cis =an kor orano an =an",
"ene a= kar hi ka a= erampewtek pe ne kusu",
"ora a= ukoonkami kor sorekusu okkaypo nispa i= erampokiwen wa",
"a= onaha kor wa okay pe a= yupihi tun a= ne p ne kusu a= ukousaraye wa",
"sekor yaynu =an kor arpa =an ayne",
"a= sike a= kar h_ine iwak =an hine an =an ruwe ne orano",
"ene oka wen sampe kor pa p okake ta nen ka oka yakka wen kusu",
"orano a= resu pon a= poho ne wa kusu",
"orowa a= se wa san =an",
"ne kur a= ramu kur a= ruska kor",
"a= ekasihi upsor a= oahun w_a",
"tapne kane ne ruwe ne wa yaykewkor =an kaspa hene ki ka somo ki korka",
"a= rayke pa hoski no unuhu ne ya ona ne ya ki pa",
"yayeasirkar yakka pirka",
"ikoytupa pa kor okay pe ne kuni a= ramu hine",
"nep a= e rusuy nep a= kor_ rusuy ka somo ki no okay =an w_a",
"ora kuca sapte pa hine",
"sekor hawean kor",
"yak okake ene iki pa h_i ne kus_",
"konto a= hekote nispa nep ka wen kamuy kononnoytak wa ne noyne",
"wa kor okay =an w_a",
"rupnemat ka an ruwe a= nukar kor an =an wa",
"tantane pon poro =an nennen ruwe ne a p",
"ipe =an a ipe =an a orano oka =an ruwe ne wa",
"sekor haweas ruwe ne hine ora hosipi =an",
"konto pon a= yupi sine ancikar ene hawean h_i",
"an =an ruwe earkinne i= eramutuy hine",
"hotke wa patek an w_a",
"iwan pa ek akusu sonno poka",
" utarehoski",
"poro hure seta i= ekari arpa",
"akusu nisatta a= e= sir'epakasnu kusu ne na",
"cip sikno a= rura hine",
"katkemat hokuhu oro ta arpa wa",
"sinep ka isam no",
"cise or_ ta ka a= racitkere ne kusu",
"cise soy pakno ek kur anakne",
"mippo a= nukare kus oro ta paye =an h_i orano",
"kamuy opitta a= onaha sorekus tapne ne hi nu h_i oraun",
"ene wenkur okkaypo sekor a= i= ye p ne a korka",
"tane kamuy tono ka a= pirkakuronnere",
"sekor yaynu =an w_a",
"rewsi =an usi ta suy arki =an akusu",
"katkemat'utar a= erampokiwen korka",
"rapokke ape homar kor",
"kamiyasi ka ray wa an",
"asinuma ka i= nukar h_i kusu",
"poro wa poro wa orowa",
"cis =an kor ki ora",
"tane onne =an siri ene an h_i ne kusu",
"asinuma anak pokoinne =an",
"i= ka osike kamuy patek kasi osike ru somo ne",
"menoko kar pe ani sake a= kar wa sorekus sake ",
"ora nispa a= ne pirka =an sekor hawoka kor",
" orano arpa =an ayne si poro nay an h_ine",
"ora suy kotan kor utar a= yuputari tura",
"konto a= utari utar a= eoripak h_i ka kusu",
"orano a= kor ekasi anak aoypepi sirka ta anu wa",
"i= eoripak etakaspare ki pa kor oka =an ayne",
"yakun kese a= anpa p ne sekor haweoka",
"nep a= sitoma ka nep a= kor_ rusuy ka somo ki",
"a= e= kousaraye kusu ne kus",
"orowano konto sisam puri an wa sorekusu sisam puri an wa",
"ekimne =an akusu iwor or_ ta sorekusu suwop",
"a= ekasi an w_a",
"nep ka moto an wa ne hawe ne nankor kusu ki",
"hokure itak",
"a= saha a= kemnu p ne kus_",
"orano ipe anak i= ka osike wa san pe ne kusu",
"sine utar_ ne sine apa ne ukar =an pe ne yak a= ye sekor",
"aeyayramekotep oka wa ani a= kor son a= epakasnu yakun",
"teeta kane a= poutari topattumi",
"iruska h_aw ani ene hawean h_i",
"katkemat ne ya menoko ne ya uekarpa",
"orano unukar =an kor utaspa a= ki kor",
"a= kor okkaypo a= karku nispa an kuskeraypo",
"orano aep ka a= ehapap",
"poutari usi  oro ta paye wa",
"a= tura  Iskar emko wa ki okkaypo ne yakka kewehomsu pa kor ora",
"a= rayke wa ek =an",
"a= eyaysempirmina kane kor",
"somo cise or un hosippa =an pe ne na",
"nep a= eykoytupa nep a= kor_ rusuy somo ki ora",
"a= utariutar ne horkew kamuy sapaha ri pa wa hopunpare pa",
"moyono kotan a= ne hine oka =an rapok",
"u kasi peka",
"wenkur irammokka wenkur ki p ne kusu",
"ora nep ne ruwe ne se wa iwak",
"ne a= onaha ka hopuni hine ehotkey ta arpa inkar akusu",
"tuyma yakka sinnurappa anak uneno an pe ne",
"nen ka kim un aca koypuni kur ka isam na yaykoypuni wa ipe",
"at apaotki apa noski a= tuye  a= tuye h_ine awosma =an ruwe ne akus",
"sorekus a= onautari sirkunne kor i= yewemkotumam pa wa hotke =an",
"inonnoitak a inonnoitak a ayne",
"oharkisoun puyar harkiso wa ikirihi a= kar",
"a= yaykoyupu ",
"a= kor huci koypuni hine",
"a= kor nispa asuru a= nu a= kor_ nispa ne haw ek h_ine",
"onne ne manu p a= kokironiwkes kusu ikoytupa ne manu p a= ki a yakka",
"eun  e= isam yakun a= erampokiwen kusu tunas e= unuhu ka isam nankor kusu",
"ne wa an pe kusu hene ya",
"sekor yaynu =an",
"to kor kamuy eun a= ye wa a= hoppa hine",
"ki hine ruwe ne hine",
"sekor matnepo ye kor",
"sorekusu ineapkusun askay wa iki ya ka yuptek wa iki ya ka a= eramiskari",
"okake a= uhuyka kusu ne",
"u rekno kakkok pawasnu hike",
"sorekusu marattokor =an wa sorekus_ itak =an pe ne kus_",
"a= ciskar kor oka =an",
"oraun neno ne yakun oraun",
"asinuma ka a= e ka eramiskari p ne korka",
"tunasno inne kotan poro kotan an h_ine",
"sine okkaypo itak ruwe ne",
"naa e= apkas ka eaykap ponpe e= ne",
"sorekus_ nep a= sitoma ka a= kor_ rusuy ka somo ki no ki rapokke",
"poro ketusi tomo tarusi hine ora",
"koaskay kur_ neno koaykap kur_ neno ne hikeka",
"oraun pirkano sorekusu",
"supa hine i= ere akusu keraan",
"pirka upen kam a= pa siri an",
"maknatara hine an h_i kusu arpa =an h_ine ipuyaroposore =an akus",
"e= yuputari e= tura wa oro ta e= an yak anak",
"oro ta kimuspu or wa a= rura coypep",
"tono ne ya ewtanne pa sorekusu ki wa",
"hat poronno oka wa ani a= e= resu",
"apa a= pita hine suke =an h_ine ora ipe =an wa hotke =an katu anak ene an h_i",
"ne cicikewnitney ka a= rayke korka",
"aoka ka tane onne =an siri ene an h_i ne kusu",
"tane onne =an siri ene an h_i ne kusu",
"kosonte noiwan iwan kosonte",
"kamuy tono an hine siran akusu",
"hunak un ne ya",
"makanak iki =an yak a= ehese ya",
"ene keraan pe patek a= e wa",
"aynu opitta cise or ta mokor wa oka ruwe ne hine",
"sekor haweoka kor mina kane wa",
"orano konto kotan nuyeotke pa sorekusu a= wenpakasnu pa ruwe ne hine",
"nepki hene ekimne hene kipa",
"neun a= sa se yakka",
"upakno uneno coypep a= ukowsaraye wa ayne",
"a= ye usi ka isam pe ne kusu",
"horkano an h_ine ahun hine",
"sekor hawean =an akus",
"a= eyaykamuynere kor an",
"na te wano poka apunno ratcitara oka =an kusu",
"okake ta ay kar kor an hawe an ne a p soyne =an hine",
"soy peka kina rataskep mun rataskep a= kor huci kar kor",
"sorekusu nep a= esirkirap ka somo ki kus_",
"sekor a= kor huci hawean kor konto",
"ayne a= kor tomari or ta arpa =an akusu",
"u hawkor a h_i",
"pokor yakne a= santekehe situri kus ne",
"konto nea poniwne noyne an h_ikehe",
"kamuy or_ ta a= kor kus ne menoko an pe ora",
"sake kor pa kor ki",
"a= acaha pirka kor pe puyar kari apa kari soy a= o hine",
"ney ka pokor wa iomap po ka an",
"sekor kane a= kor huci hawean kor ki kor oka =an akusu",
"a= ekasi i= resu hi ne hawe an ruwe ne kusu",
"ape etok ta a= sike  sisam ta a= sike anu h_ine ora",
"suy orano ka suy soyne hi ta osi ",
"a= kosinninu wa an =an a p",
"wa atuy wakka a= nise akusu",
"ene okay pe a= sitoma",
"a= ona ene hawean h_i",
"nep ka sayo a= kar pe e= kor_ ciki nep i= kore yakne",
"nea a= yuputari ka",
"earkinne kamuy tono eyaykopuntek",
"hine ora a= sikehe pita wa nukar orano",
"matnepoutari poutari cise sikno okay pa p ne kusu",
"a= eywankep ne yakka",
"ki ruwe ne",
"esipinpa p a= huraypa ne ya a= komuy ne ya ki wa",
"oro ta oni ek h_ine",
"cip or un pirka kane p a= rura",
"ora oka =an a p",
"sekor hawean =an akusu",
"ecioka eci= oka wa kusu",
"a= acautari arsoke a= unte pa hine orano",
"kunneywano orano uekarpa pa",
"a= poutari ka rupne pa wa a= yuputari poutari ka rupne",
"sekor haweoka kor",
"a= sitoma wa kusu",
"p u yao usat",
"a= kannare a= poknare a= kannare ne kusu",
"a= kor ekasi ene hawean h_i",
"hemanta kusu atce wa a= yupihi ne a h_ike anakun ene i= sikatkore wa",
"kunne kumi us",
"poniwne okkaypo sinna unihi a= kar SITARI ki wa",
"a= unuutari sorekusu sinrit mintar opaye kuni",
"asinuma ka puyar corpok un hacir =an w_a",
"te ta utar_ nimaraha",
"orano cip ani Iskar putu ta a= i= rura h_ine kamuy tono or_ ta awosma =an",
"a= macihi pakkay hine a= aca oro ta sap =an h_i orano",
"onumanipe =an kus ne na",
"orano nea a= matnepoho ",
"orano nen nen nea nispa i= koysoytak",
"a= unu earkinne ",
"Eyaykopuntek",
"tane onne =an siri ene an h_i ne kusu",
"asinuma anak pokoinne =an",

# DATAPT. 3
"epakasnu nen ka korka somo i= ki",
"cip sirkote cip hine yanke hine",
"sekor pa kusu yaynu =an",
"kane sekor sorekus",
"ta kuca sorekusu pa a= pa or_ kor =an arki ukewehomsu orano yuputari",
"ka okkaypo an soy utarpake ta",
"sam arpa =an orano ta a= ape sitoma p ka",
"hawean kusu h_i orano sekor",
"hawoka sekor sonno ki",
"hawean a= kane ki sekor wa onaha",
"hawean sekor kor",
"putu ne pa un wa Yupet kane wa topattumi tap utar",
"kasi mikemike kosinninu an pe orano wa ne h_ike p a uk h_ine a= kor san a=",
"suke wa a= saha i= pon koyyani",
"unuhu sorekus ka pirkakuronnere a= a=",
"sekor i= hawean kor yan siknure",
"a= sumawne wa nukar apunno siri",
"ka no somo ki ipe antehoku a=",
"pisakku upsoro sanke sirokane wa a= a=",
"orowa wa",
"ne ruwe honkor_ ka",
"siri w_a yaynu sekor ne =an",
"suy paraparak oka nu iruka suy kor a= tu h_e =an saha re kor ki a= hawe",
"an pe ruwe a= ramu ne ne usu wa kuni",
"a= utar ora isimne utari tura wa rewsioka =an h_ine i=",
"a= i= koterke hekote i= p orano ye hine ayne ek nu",
"pirka yak pa humneani oari",
"hawean kor sekor",
"a= nanu erampewtek ka oro hi",
"sekor hawean h_ine hawas h_ine",
"ora ossike a= an ta",
"cise kamuy kocaranke a= ka kor",
"yakun an pe ne ray w_a",
"ne ye a= a= ne aynu un sekor usi Kusur ruwe",
"ka poro cise hine ki sonno si an eun pakno otuye",
"yak ne a= tapne kusu wa ye kane ne kusu ne e= a= rayke wa ruwe",
"oka ayne =an",
"ne korka a= rayke i= ruwe",
"somo nep a= ayne =an rusuy ka ka e nep kor_ poro a= rusuy ki",
"somo kunak =an ipe ka poho wa isam a= sinne",
"=an un oro akusu ahun",
"ta =an h_ine ahun a= arki uni =an akusu",
"a= cape a p h_i a= hoyupu nukar kusu nea ne suy resu siri suy",
"ruwe ne isimne payeoka pa oraun akusu",
"kor a= son",
"pakno sorekus pa a= hi rupne ka orano poutari",
"nea i= sekor_ cisekonnispa kowepekennu",
"wa a= i= maketa",
"otke u kane",
"a= =an an kar a= ka kor pe mippoutari e ayne",
"eci= kore i= p eci= eci= i= wa hopunpare i= cotca usa ne",
"ren ne pakno",
"=an ka asinuma pokor wa",
"a= wa a= wa kar easirkar pirkano",
"or arpa un tura a= =an w_a kanto wa",
"hawean y_a wa ineapkusun ka a= paroaskay eramiskari",
"an ne tane onne pa h_i siri =an ene kus_",
"a= saha kur ne",
"hine kimun =an ye kosneno yak a= p kus ki ne hine a= oraun se",
"hopuni ekasihi a= ki no ka sineanpeta somo",
"a= korka onaha a= erampokiwen",
"kor nispa kor emko Iskar sake sinnurappa utar utari ora pa a= kor_ eun",
"aynu ukoparaparak nimara kor",
"kewtum wen a= neno kor somo oka tewano ne anakne kus",
"wa kor ora a= i= hawoka sekor sinen ipere ne konto pa",
"pa an siri pirka wa yak iki ene nukar",
"ya nuwe a= ne koan coypep onaha",
"ne kus_ nen p somo ki yakka ne ka kar ka tomot",
"ka ki =an somo no hawean sekor",
"a= poho sorekusu po wa nu koan ki",
"matkaci kor a= wa sirkoetaye a= tekehe",
"an hure rek kasi aynu ahun rek siporo kane hine seske tanne rerar",
"h_ine hawean pis ta kor h_ine san sekor soyne",
"wa a= ruwe ne reska an",
"hawean sekor =an",
"wa ruwe an ne",
"an' rusuy pe sikaosomare",
"sinep menoko wa soyne",
"hine ora ki hawean kor sekor kotankonnispa",
"ere okay ayne kor a= a= ep pirka =an",
"kor a= hine karkar pita kor eyaykopuntek sikehe etuhu earkinne",
"a= sekor yuputari haweoka kor",
"ne pa niska kami kusu p anakne",
"kusu h_i sekor hawean kane",
"iki eci= i= eci= wa neno kore",
"akusu ki",
"=an wa e= an ye p ki somo ka a= pon kusu no a",
"an pi ruwe nep ne pirka somo ka",
"arki uni ta korka =an a=",
"hawean ene kur ki kor kotan h_i akusu",
"kim ta ta =an wa oro cisekar",
"pe sawot sawot oka oka ka ka tumi sorekusu kem pe",
"sama =an ka ta ki somo anakne asinuma orano arpa",
"a= sineanta esoyne soyene akusu humas h_ine unu",
"ka a= nep no sorekusu a= rusuy sitoma kor_ somo nep ki",
"e= e= e= sekor inawcipa hawean kohokuste anu p hine unuhu kor",
"kus_ a= ne sak pe po ka",
"wa ekasi itak ruwe na kusu itak sekor tapne a= tapne ne i= ne e= hoppa",
"a= iaskeuk wa nispa arki a= kusu Yupet emko utar kor un hekote kor ikutaspa sake",
"=an sekor ki hawean kor yakka",
"onkami a a onkami kor ekasi orano a=",
"kor ne iruka",
"=an sekor yaynu h_i ruwe makanak an ene hine ne ne an",
"ek =an =an h_ine =an ta h_ine a hopuni ape mono sam",
"yupi ka eyaykatuwen a= siknu a =an oraun a= ne wa tura sinen wa",
"a= pirkakar kusu ekimne ere =an ekimne a= rusuy wa kar =an wa a= wa pe a= aca",
"=an turepta paye cip kusu ani =an",
"a= ruwe hawean saha tap ne kane ne",
"kor =an suy tususke =an arpa",
"a= kar hine orano pirka ki pa cise utari",
"nu isam hikeka hawe ki sekor a= haweoka ka kor",
"ayne a= ani kar pe usa a= okay parkoinunnunte wa",
"matnepoho paro a= na p ne osuke pon",
"ta ki p ruwe kotan a hine ta ne enkor_ arpa kotan kim =an",
"kor a= nukar",
"akusu nukare hawean a= ruwe sekor =an ne akus_ i=",
"akusu w_a =an inkar",
"orano iwak i= sam seta pon_ euneun =an kor a=",
"pon ki wa karinpa kor ku ki",
"un a= cisehe",
"=an os ne pe yuputari episne sap na e=",
"wa karip wa ne kar a=",
"arpa p korka ne =an ranke",
"ka saha nukar siri a= po kor kor",
"e= arki yupihiutar nisatta nankor na",
"resu pirka e= supuya mataki wa eci= e= akutari otte e= yak pirkano i= na okake",
"kuni a= sorekus acautari =an wa e ekimne anakne oraun p",
"yaoraypa u",
"ewtanne ne aynu wa yakne",
"nispa an usi ne sorekusu",
"yupi yakka ruwe a= =an oasi ukoyki neun turano ne kusu ne",
"kusu a= hi eokok hemanta",
"akusu itak =an sekor",
"koonkami hoski i=",
"itura _hine =an paye =an asinuma ka h_ine",
"ya makanak ne",
"h_i yupihi a= hawean ene",
"a suy ne =an konto oka orano wentarap ruwe akus suy =an p",
"un inumpe ka peka",
"i sap kusu",
"i= a ek ta mono tukari hine h_ine",
"wa po ta kopan an humne kusu pa =an konto oka",
"a= makan se ki a= unu a= eun rayke p",
"esoyne akus ne toykohepututpa oka humas hine ruwe",
"cep satke a unuhu a= rura rura cepkoyki =an wa a kor a= a= wa",
"kirpu hoka kusu h_i hine unno siran ne orasitomne ruwe",
"a= enkasike",
"ruy a= =an arki ruy kus ne sap wen ancikari a= =an wen epotara utari akusu",
"a= ruwe ne huci ora kor hine erankarap pa utar",
"easir yak ne",
"mom wa ru oahun poro ne an nay or pe ru somo pet",
"pawetenke sekor kor kotan kur",
"oka somo ka hepunpa no ren pa ayne ka rok hepokiki sonno ki pakno wa",
"ne ne ruwe tapne kane",
"ka utar unu =an ose a= orano unuhu oka kor kor kasi",
"soy ta cise patek sinot kokopan =an a= wa ka i= tura or_ wa hekattar_ ta soyne",
"a= eyaynita tanpe kusu",
"ka a= siknu eaykap wa",
"pa p aynu pa nea nispa kor_ nimara opitta kor rura Iskar emko nispa ora eun",
"hine nipek ape uni un a= maknatara siran h_ine",
"korka saha ka a= ihoppa",
"an hekaci a= korka =an an sinen ne wa ne",
"ne rep tekehe an cikuni ni",
"a= hekote sorekusu onaha eyaykopuntek a=",
"sine h_i a= ne ki ruwe akusu ekasi hawean ancikar ene",
"=an w_a akusu =an rek ta an puyarsikrap",
"kur arpa na soyke =an kotan ta kor",
"aynu an pe ne okay wa",
"=an sinot a= ki h_ine =an =an a oka nay kor e= turasi an p a kay",
"kor earkinne i= a= a= wa kor huci omap ekasi",
"kocaranke a= a",
"=an tura wa wa a= arki",
"wa kusu pe ek =an i= rura a= ne",
"somo ne no p eikasuy ruwe easurani",
"kur siketoknawa soy eramiskari a= arki okay ta tun ruwe wa ne",
"korka an =an ruwe turano orano ne",
"ne akusu ruwe a= racitkere",
"ne ki somo no ruwe korka arka okay",
"a= a= poro paye =an saha yupi kusa orano h_i",
"kor kus an wa ne pe",
"pa or_ utar ta hine ne aynu kor petaru a= osurpa",
"h_i kusu neno rek haw kikir_ ki",
"hine kotan isimne epitta sorekusu apkas =an",
"pakno ne ta kor",
"epunkine a= eci= ki yakne sitoma sorekus_ ka eci= nep somo",
"ka ek asinuma poro okkaypo h_ine wa a= =an ewtanne pirka hinak pe",
"kouk anakne a= patci utar ka sintoko",
"akusu wa itak sekor a= eyairayke =an",
"i= hekoopi aca a= p eyramante epakasnu ka wa utar asinuma",
"kus nankor na ne epirka eci=",
"wa kononnoytak aynu e= wen kamuy usa re sorekus",
"hine pirpa ka a a nanuhu ewonne ewonne",
"kor_ ki ani",
"i= kar pa pirka wa mire amip",
"a= wa ciki a kor an katkemat siknu",
"ki oka nep rusuy a= ka kor_ rusuy somo nep no =an a= e",
"hawoka sekor kor",
"pa hoyupu =an wa paye emko a Tokapci hine ta paye p",
"a= wa poho poro nea rapokke",
"isam ne yakun matnepo",
"=an wa w_a =an inkar siknu",
"w_a nepenepo keraan",
"hawean h_i =an ene sekor h_awean akus",
"suke i= ipere kor a= ekasihi wa",
"kamuy hum arki",
"kusu ane kem ruwe teke a= omare h_i kem",
"ne hawean sekor ruwe akusu",
"kus ne ene pe ikipa =an isam h_i ka",
"pa uhuyka pa kouhuyka a= a= wa cise",
"hine akusu apkas to nispa okari an mosir sine ne =an a=",
"wa somo kusu ki ka ekirus e=",
"suy nure ne wa i= na ye ar",
"tura kusu arpa arpa hine =an pe h_ine rusuy ne =an a=",
"cikoykip sorekus ne a kamuy korka",
"ka kamuy sorekusu nankor koan ki ka e= nuwe yuk kusu",
"ciraekatta suy os ruwe nea hine ran ne hemanta akus_",
"nea ki akus soyne pon menoko",
"wa ta unuhu oro arpa",
"cise kor san =an an kuca ruyno",
"konto pe =an p =an a an h_ine ne honkor",
"pon wa i= sanke nukare oni yakne",
"etakasure a= pirkakor sa a=",
"ye ye ne p sekor ne kunak konto a= ona kus",
"sonno w_a keraan",
"sorekus_ aynu sake",
"na tap aynu pa p ne anak neno iki neno tap",
"okay topattumi i= pa eyayparoyki pa a wa siren patek ki ne p kor p pa",
"orano hine konto hopunpa =an akus kuneywa ipe",
"cise kar usinna a= wa usinna",
"kocaranke a mosir huci a= kor ka",
"yakka an etuhu kor huci oka ipe kor karkar ne a=",
"ek yakun wa hotke",
"akusu akusu kunne tere sirkunne wa okay",
"nu a= hawe isam ka onautari",
"uyna ramu kor ne kor a= ekasi wa a= a= kuni huci kusu",
"ene wa sekor wa an oka h_i wa ika hawe katu ne ka yaynu pa anak siknu arki nep pa",
"cip or orowa omare a= wa",
"=an no ruwe iteki nani =an kus p ne iwak oraun ne ona kunak ye a= iramante hine",
"kus_ wa pita wa =an ipe ne a= =an wa apa oripak a= maka =an ahun tura suke ruwe",
"ne korka ruwe",
"sine ancikar tan ukuran",
"wa yupihi ka e= retar pone takup",
"kamuy katkemat ape huci",
"son kor sorekusu a=",
"ekasi hine utar sineanta ora ekimne a= kor",
"p a= ne p poniwne",
"oyki yupi tokap an a= kor etoko a=",
"h_ine kotanopes oyamokte kor =an a=",
"ora a= ta h_ine ne =an uni ruwe arki",
"ne sikrapparappa akusu rapokkehe ki h_e =an ponno",
"a= iteki pirka yak a= no esina ye",
"nep pon_ ni hemesure e= kor nep seta un e= ka",
"or ki a cise kor peka oka ruwe p tumam =an ne",
"ni ruwe p a omare corpok samam ne a=",
"an i= arpa neno yakun kosunke no wa a sorekusu somo",
"a= an neno yakka matnepo katu pirka ne wa",
"wa un nukare etoko hosipi e= wa e= e= tura e=",
"korka sumawne ne p ki =an",
"itak huci kusu kor a a a= itak",
"un pa kur ta horipi sorekusu =an konto oro etamtarara ora kotan a= kor a= tasiro",


#DATASET PT. 4 OMGOSH
"kor saha ora a= pirkakor ki sorekusu a=",
"an ne saha kor cis ruwe kusu a= osisoun",
"ni ora yakka a= hine ne poronno uekarire",
"=an wenkurkoturse kus",
"ki hempara kor hempara ayne sikopayeoka",
"sekor kor itak =an",
"anakne cep ne",
"yakka ne kur anak ka yakka sukup uehosi nen ne somo",
"sorekus a= kor pakno ne son nispa wa nispa isam",
"ora yayka yaynankapirpa hine",
"a= ka asinuma poka rusuy sinep rayke",
"e= an ne pe wa wa ekirus",
"oripak asuru nupuri kor kamuy wa eun kamuy kamuy ora arpare a= ona",
"ora ka a= pokor saha =an ka sorekusu pokor wa ruwe oka easir ne yuputari a=",
"na enune ki",
"hine pa =an pis arki oka peka a",
"a= an wa osura esoyne na",
"hopuni a kor an cis a ayne cis hine",
"pa ani emus sorekusu utar ukewehomsu a= yupi kewehomsu",
"=an nep ta ek ru h_ine sitcininanina ka ne seta kusu oraun akus upas",
"hine akus_ =an soyne sirpirka",
"huci a= hawean kane sekor kor",
"anak asinuma nepki kor cise or_ ki ta an a=",
"yayeynonnoitak suy =an wa",
"epakasnu yakka ne yakka kemeyki toyta ne",
"oro ruwe aca ta a= =an ne sap",
"tane sironuman kusu",
"wa asinuma =an ka korka tane onne",
"hosipi w_a =an",
"a= kusu e= =an kor ne resu ruwe ani tu oka",
"w_a =an sekor yaynu",
"eyaykopuntek ki a= ka kor",
"okay korka noyne siran",
"utar ki use sorekus",
"konto ruwe ye hine sekor orano kane ne a= yak hawas",
"kusu kusu ne ciresu ayay",
"sokar hoku a=",
"orano p ne pe p =an kemeyki ki ne patek askay kus_ a=",
"ka e mippo =an pakno korka pa pe kar a= siknu",
"ki somo e ka",
"w_a hopuni =an kuneywa",
"h_i wentarap =an sekor",
"a= pirka ciki ahunke he",
"yuputari siren kor utar h_ine a= a= kotan yuputari utar otuwaspa a=",
"ta =an h_ine cise arpa inkar a= akusu esikkankari wenkur =an kor an soy",
"an poronno p pirka",
"ciki ka =an pa ika a= ora nen wa aynuhunara aynu",
"kus hontom sukup kor uk a= a= pe or_ ta ta wa ne kamuy",
"ekasnukar e= nankor macihi",
"utar anakne ne horkew i= ka opiwki kamuy",
"kusu =an ipekoyaywennukar =an =an yakka iperusuy wa pirka korka wa ray",
"p ki a= ne kusu opitta yakka yayapasakka aynu a= ronnu ora",
"ne nen yakka kocaranke wa",
"wa wa or ne cise hat an",
"yayramekotpa hike somo yayramekotpa ora",
"cise y_a ineapta nispa an eramiskari ne or_ ka ta siran wa a= usi siporo",
"a= kusu turesihi enitan ora ne ka a= ne apkas ka asinuma ta ka sautarihi pe",
"=an =an ne kor apa ukar utar_ ne sine sine oka ayne",
"=an kor cis okake an orano orano =an ta",
"a= hi pe ene ne ka a= erampewtek kusu kar",
"wa okkaypo erampokiwen i= a= kor ukoonkami nispa sorekusu ora",
"a= okay ne yupihi onaha a= kusu ukousaraye tun wa wa a= p a= pe ne kor",
"yaynu arpa kor =an ayne =an sekor",
"sike ne h_ine iwak an ruwe a= =an hine =an orano a= kar",
"wen nen wen kusu yakka p ene kor okake sampe ta oka pa oka ka",
"pon poho orano a= ne wa resu kusu a=",
"a= se =an wa san orowa",
"kor kur ramu a= ne a= kur ruska",
"upsor a= w_a ekasihi a= oahun",
"somo wa ka kane tapne ne yaykewkor ne hene korka =an ki ruwe kaspa ki",
"ya a= hoski unuhu ki ya ona ne pa ne pa no rayke",
"yakka pirka yayeasirkar",
"kor pe ramu ne a= kuni hine pa okay ikoytupa",
"okay a= ka rusuy =an no kor_ rusuy a= ki nep nep e somo w_a",
"ora kuca sapte pa hine",
"sekor kor hawean",
"okake kus_ ne ene pa yak iki h_i",
"a= hekote kononnoytak ka noyne ne wa nispa konto nep wen kamuy",
"okay =an wa w_a kor",
"an wa ruwe kor nukar an =an rupnemat a= ka",
"a poro ne p nennen ruwe pon tantane =an",
"orano ipe ne wa =an =an a ipe =an oka a ruwe",
"sekor ruwe ora haweas hosipi =an ne hine",
"hawean h_i ene pon a= sine ancikar konto yupi",
"i= an eramutuy =an ruwe earkinne hine",
"an w_a patek hotke wa",
"iwan ek pa akusu poka sonno",
"poro arpa hure seta ekari i=",
"e= na nisatta ne a= akusu kusu sir'epakasnu",
"a= hine sikno rura cip",
"oro hokuhu arpa wa ta katkemat",
"isam sinep ka no",
"ne ka cise kusu ta racitkere a= or_",
"ek soy kur pakno anakne cise",
"h_i kus paye ta oro orano a= =an nukare mippo",
"oraun nu onaha ne sorekus h_i kamuy tapne a= opitta hi",
"p korka a ne i= sekor ye ene a= okkaypo wenkur",
"kamuy a= tane pirkakuronnere tono ka",
"w_a yaynu =an sekor",
"=an arki rewsi ta akusu =an usi suy",
"katkemat'utar a= erampokiwen korka",
"kor homar rapokke ape",
"ka an kamiyasi wa ray",
"kusu ka h_i i= nukar asinuma",
"poro poro wa wa orowa",
"=an cis ki ora kor",
"=an siri an h_i tane ne onne kusu ene",
"=an asinuma pokoinne anak",
"ru ka kasi kamuy somo ne osike patek osike i=",
"kar a= kar pe wa sake sake sorekus ani menoko",
"=an a= kor pirka hawoka ne nispa ora sekor",
"h_ine nay ayne =an an poro orano arpa si",
"kor tura kotan yuputari suy ora utar a=",
"h_i utari a= a= ka kusu utar eoripak konto",
"kor anak anu aoypepi sirka orano a= ekasi ta wa",
"oka ayne etakaspare kor eoripak i= ki =an pa",
"ka kor_ somo rusuy nep ki sitoma a= ka nep a=",
"ne kusu kus a= kousaraye e=",
"puri an wa orowano an konto puri wa sisam sorekusu sisam",
"akusu ta sorekusu =an suwop ekimne or_ iwor",
"ekasi a= an w_a",
"ne nep moto an ka ki ne kusu hawe wa nankor",
"a= p saha a= kemnu kus_ ne",
"wa osike ne kusu i= anak orano pe ka ipe san",
"apa ne ne sine a= ye pe utar_ yak sekor ukar ne =an sine",
"a= a= wa son oka epakasnu ani yakun aeyayramekotep kor",
"kane topattumi poutari a= teeta",
"h_i ani h_aw iruska hawean ene",
"katkemat menoko uekarpa ya ne ya ne",
"orano a= ki kor utaspa unukar =an kor",
"a= nispa kuskeraypo karku okkaypo kor a= an",
"a= aep ka ehapap orano",
"ta paye oro usi wa poutari",
"pa emko ki kor yakka kewehomsu ne tura ora a= okkaypo wa Iskar",
"ek rayke a= =an wa",
"eyaysempirmina kane kor a=",
"na un ne pe somo hosippa cise or =an",
"a= eykoytupa rusuy nep ki a= kor_ ora nep somo",
"ri a= wa sapaha ne pa kamuy hopunpare pa utariutar horkew",
"rapok ne moyono kotan a= =an hine oka",
"kasi peka u",
"kusu ki irammokka ne wenkur p wenkur",
"ruwe se ne ora wa nep ne iwak",
"arpa onaha hopuni akusu a= ehotkey ta hine inkar ne ka",
"uneno pe tuyma anak sinnurappa ne an yakka",
"aca nen koypuni isam wa kur kim un ka ipe ka yaykoypuni na",
"akus a= ne a= noski tuye tuye ruwe at awosma apa apaotki =an h_ine",
"pa i= sirkunne wa hotke yewemkotumam a= kor sorekus =an onautari",
"a ayne inonnoitak inonnoitak a",
"harkiso kar ikirihi wa puyar a= oharkisoun",
"koypuni a= hine huci kor",
"haw nispa ne h_ine kor_ nispa ek a= a= a= asuru kor nu",
"yakka kokironiwkes ne manu a= ki manu p ikoytupa ne p kusu a a= onne",
"a= eun erampokiwen isam nankor kusu unuhu e= tunas ka isam yakun e= kusu",
"hene pe wa ya kusu an ne",
"yaynu =an sekor",
"a= to ye a= kor wa eun kamuy hine hoppa",
"ne ki hine hine ruwe",
"kor sekor ye matnepo",
"ka ya wa ka ineapkusun iki eramiskari wa iki askay sorekusu yuptek a= ya",
"okake a= ne kusu uhuyka",
"kakkok hike rekno u pawasnu",
"pe =an marattokor sorekus_ kus_ sorekusu ne =an wa itak",
"a= ciskar oka =an kor",
"neno oraun ne oraun yakun",
"a= korka e eramiskari p asinuma ka ne ka",
"an kotan kotan poro h_ine inne tunasno",
"okkaypo sine ruwe itak ne",
"eaykap e= apkas ponpe e= ka ne naa",
"somo ka sorekus_ ki sitoma kor_ ki rapokke nep rusuy no a= a= ka",
"ora hine poro tomo tarusi ketusi",
"neno koaskay hikeka neno kur_ ne koaykap kur_",
"oraun pirkano sorekusu",
"keraan i= akusu hine ere supa",
"pa a= siri an kam upen pirka",
"akus =an an arpa maknatara kusu hine h_ine ipuyaroposore =an h_i",
"yak e= tura wa e= oro anak yuputari an ta e=",
"a= oro ta rura kimuspu wa coypep or",
"wa tono ki pa ewtanne ya sorekusu ne",
"hat ani wa oka e= a= resu poronno",
"ipe an katu suke wa apa a= hine hotke h_ine =an =an ora =an h_i anak ene pita",
"korka rayke ka a= ne cicikewnitney",
"onne ne siri ka =an tane an aoka kusu ene h_i",
"h_i siri kusu tane ne ene =an onne an",
"iwan kosonte noiwan kosonte",
"an tono siran hine akusu kamuy",
"ne ya un hunak",
"makanak =an yak ya a= ehese iki",
"ene e pe keraan patek a= wa",
"mokor hine aynu wa ta ruwe opitta or ne oka cise",
"kane mina sekor kor haweoka wa",
"a= sorekusu kotan nuyeotke hine wenpakasnu ne pa pa ruwe orano konto",
"hene hene ekimne nepki kipa",
"sa neun yakka se a=",
"ayne ukowsaraye coypep a= wa upakno uneno",
"usi ka pe ye a= isam kusu ne",
"ahun horkano an h_ine hine",
"akus =an hawean sekor",
"a= an kor eyaykamuynere",
"ratcitara kusu =an na te poka apunno oka wano",
"p a kar an ta hine ay okake soyne kor ne hawe an =an",
"rataskep soy huci peka rataskep a= kina kor kor mun kar",
"esirkirap ka a= ki somo nep sorekusu kus_",
"kor huci sekor hawean kor a= konto",
"a= tomari =an akusu or arpa kor ta ayne",
"a h_i hawkor u",
"kus pokor situri santekehe a= yakne ne",
"poniwne noyne nea an h_ikehe konto",
"ta menoko pe an or_ ne ora kamuy kor kus a=",
"sake kor kor pa ki",
"a= kari puyar soy pirka kari pe hine a= o apa acaha kor",
"ka ka pokor po an ney iomap wa",
"a= kor kane hawean oka huci =an kor kor ki sekor akusu",
"hi resu ruwe ne an hawe ekasi a= ne i= kusu",
"sisam a= ta a= etok h_ine sike sike ora ta ape anu",
"soyne suy suy ta ka orano hi osi",
"a= kosinninu wa a p =an an",
"akusu nise wa wakka atuy a=",
"sitoma pe okay a= ene",
"hawean h_i a= ene ona",
"pe e= sayo ka yakne kore ciki i= kar nep a= kor_ nep",
"ka nea a= yuputari",
"earkinne kamuy eyaykopuntek tono",
"orano wa hine a= ora pita sikehe nukar",
"poutari pa cise okay ne sikno matnepoutari p kusu",
"yakka eywankep a= ne",
"ne ki ruwe",
"komuy wa huraypa esipinpa ne a= a= ya ne p ya ki",
"oro ek h_ine ta oni",
"a= pirka rura kane p un cip or",
"ora =an a oka p",
"sekor hawean akusu =an",
"kusu eci= wa ecioka oka",
"arsoke hine pa a= acautari orano unte a=",
"kunneywano uekarpa orano pa",
"rupne ka ka poutari pa yuputari wa rupne a= a= poutari",
"haweoka kor sekor",
"sitoma wa a= kusu",
"u usat yao p",
"kusu kannare ne a= a= a= kannare poknare",
"hawean a= h_i ekasi kor ene",
"wa a i= a= anakun atce sikatkore wa h_ike kusu yupihi ene ne hemanta",
"us kunne kumi",
"sinna poniwne a= ki okkaypo kar unihi SITARI wa",
"sorekusu unuutari opaye sinrit a= kuni mintar",
"=an corpok asinuma hacir ka un w_a puyar",
"nimaraha utar_ te ta",
"Iskar ta ani awosma orano tono =an or_ kamuy ta putu rura cip a= i= h_ine",
"a= oro orano h_i pakkay a= hine =an sap macihi aca ta",
"ne =an na onumanipe kus",
"matnepoho orano nea a=",
"i= koysoytak nen nispa orano nen nea",
"earkinne unu a=",
"siri ene an h_i kusu onne ne tane =an",
"anak =an asinuma pokoinne",
"osike patek kamuy somo kasi ru osike ka ne i=",
"sorekus pe kar a= wa sake ani menoko sake kar",
"ora kor =an a= hawoka nispa ne pirka sekor",
"an ayne =an arpa nay si h_ine poro orano",
"utar ora yuputari suy a= tura kor kotan",
"ka eoripak kusu utari konto h_i utar a= a=",
"orano anak wa ta aoypepi kor anu a= sirka ekasi",
"kor =an etakaspare eoripak oka pa i= ayne ki",
"p haweoka ne a= kese yakun sekor anpa",
"kor_ ka somo a= rusuy nep a= ki ka sitoma nep",
"kus a= e= kousaraye kusu ne",
"sorekusu puri orowano an puri an wa sisam wa konto sisam",
"iwor =an ta ekimne suwop akusu sorekusu or_",
"ekasi w_a an a=",
"nep ne nankor ki kusu wa an hawe ka ne moto",
"a= ne kemnu kus_ p saha a=",
"ka osike wa orano san pe ne i= ipe kusu anak",
"utar_ yak ne sine sekor apa a= ukar ne =an sine ye ne pe",
"kor a= a= aeyayramekotep oka epakasnu wa ani yakun son",
"poutari teeta topattumi kane a=",
"h_aw hawean h_i ani iruska ene",
"katkemat ne menoko ya ne ya uekarpa",
"=an unukar ki kor kor a= orano utaspa",
"kuskeraypo okkaypo a= an karku kor nispa a=",
"ehapap aep orano a= ka",
"tura wa ne okkaypo kewehomsu a= yakka ora Iskar pa emko kor ki",
"a= ek wa rayke =an",
"kor eyaysempirmina kane a=",
"somo na pe cise hosippa ne =an or un",
"nep a= rusuy ora nep somo ki a= kor_ eykoytupa",
"utariutar pa ri pa wa sapaha horkew hopunpare kamuy ne a=",
"oka moyono kotan hine a= =an rapok ne",
"p irammokka kusu wenkur ki wenkur ne",
"se ora ruwe ne iwak nep wa ne",
"hine akusu ehotkey ne onaha arpa ta a= inkar ka hopuni",
"sinnurappa yakka anak ne uneno tuyma pe an",
"poho ta oro kor an arpa ka Osorkot ta a= Kuttarusi ranke ta =an ayne =an",
"koypuni ka ka yaykoypuni na nen un wa isam aca ipe kur kim",
"akus tuye ruwe apaotki noski h_ine tuye at ne =an awosma a= apa a=",
"hotke onautari =an kor a= sirkunne wa i= sorekus yewemkotumam pa",
"inonnoitak a ayne inonnoitak a",
"a= harkiso wa ikirihi oharkisoun kar puyar",
"hine kor huci koypuni a=",
"h_ine nispa asuru a= nu a= kor a= ne ek kor_ haw nispa",
"kokironiwkes a= manu ne manu a= yakka ki kusu onne p p a ikoytupa ne",
"unuhu kusu tunas ka a= yakun kusu isam erampokiwen e= eun nankor isam e=",
"yaykoyupu a=",
"koypuni huci a= hine kor",
"kor_ asuru ne haw a= a= a= nispa kor h_ine nispa ek nu",
"p kusu ne manu ikoytupa ki a= yakka p onne kokironiwkes manu a a= ne",
"isam e= a= kusu kusu isam eun yakun erampokiwen e= nankor tunas ka unuhu",
"ne ya hene pe wa an kusu",
"yaynu sekor =an",
"ye eun a= a= wa to kamuy hoppa kor hine",
"ki ruwe ne hine hine",
"ye matnepo kor sekor",
"a= eramiskari ya iki ya ka wa yuptek sorekusu wa ineapkusun iki askay ka",
"kusu a= ne uhuyka okake",
"u rekno kakkok pawasnu hike",
"marattokor =an sorekusu wa itak =an sorekus_ kus_ pe ne",
"oka =an ciskar kor a=",
"oraun neno oraun ne yakun",
"a= p korka ka e ka eramiskari asinuma ne",
"kotan inne an kotan tunasno h_ine poro",
"ruwe sine ne okkaypo itak",
"apkas eaykap ne e= ponpe naa e= ka",
"somo sorekus_ a= ki ka ka nep no rapokke ki a= kor_ rusuy sitoma",
"hine tomo ketusi tarusi ora poro",
"kur_ kur_ ne neno koaskay neno hikeka koaykap",
"oraun sorekusu pirkano",
"hine i= ere supa akusu keraan",
"a= pirka an siri upen pa kam",
"h_ine akus =an an ipuyaroposore arpa kusu h_i =an hine maknatara",
"oro e= an yuputari e= ta anak wa e= yak tura",
"a= kimuspu wa or ta coypep oro rura",
"tono sorekusu ya ewtanne ne ki pa wa",
"a= hat e= ani resu poronno wa oka",
"h_ine a= ene =an an pita katu ipe hotke apa wa h_i ora suke =an anak =an hine",
"ka ne a= cicikewnitney rayke korka",
"=an ne ka kusu ene siri tane an aoka h_i onne",
"=an ne tane ene kusu an h_i onne siri",
"kosonte noiwan kosonte iwan",
"tono an akusu siran kamuy hine",
"ne un hunak ya",
"iki makanak yak ya ehese a= =an",
"patek a= ene wa e keraan pe",
"wa mokor ruwe hine cise aynu or_ ne oka opitta ta",
"sekor kane mina haweoka kor wa",
"pa kotan wenpakasnu pa a= orano nuyeotke sorekusu ne konto hine ruwe",
"hene hene nepki ekimne kipa",
"a= se neun yakka sa",
"a= ayne wa ukowsaraye upakno coypep uneno",
"kusu isam pe ka a= usi ne ye",
"horkano hine ahun h_ine an",
"akus hawean =an sekor",
"an eyaykamuynere a= kor",
"te na apunno poka wano =an ratcitara oka kusu",
"p kor an an ay =an okake a soyne hawe ne hine ta kar",
"kina a= soy kor peka huci rataskep kar kor mun rataskep",
"esirkirap nep ka a= somo sorekusu ki kus_",
"huci a= kor konto hawean kor sekor",
"=an a= ta arpa or kor tomari ayne akusu",
"hawkor u h_i a",
"pokor santekehe a= ne situri kus yakne",
"noyne h_ikehe poniwne nea konto an",
"a= an or_ ora ta ne menoko kus kor pe kamuy",
"pa kor ki sake kor",
"pe puyar kor o apa acaha kari a= pirka soy hine a= kari",
"wa ka ka po pokor ney an iomap",
"hawean kane kor =an kor ki sekor a= huci oka kor akusu",
"hawe i= hi ne kusu an ruwe a= ne ekasi resu",
"a= ora ape ta a= sisam anu h_ine sike etok ta sike",
"soyne orano hi ta suy ka osi suy",
"an p a= a =an wa kosinninu",
"akusu wakka wa a= nise atuy",
"okay a= pe sitoma ene",
"a= hawean h_i ona ene",
"e= kor_ kore nep kar i= a= ka sayo ciki pe yakne nep",
"nea ka a= yuputari",
"eyaykopuntek earkinne kamuy tono",
"pita orano ora hine wa a= nukar sikehe",
"kusu cise ne poutari okay p matnepoutari sikno pa",
"yakka ne eywankep a=",
"ruwe ne ki",
"p ne esipinpa huraypa a= komuy ya ki a= wa ya ne",
"ta h_ine oro oni ek",
"un a= p rura or cip kane pirka",
"ora =an p a oka",
"hawean sekor =an akusu",
"oka ecioka wa kusu eci=",
"pa arsoke hine unte a= a= acautari orano",
"uekarpa orano pa kunneywano",
"rupne ka yuputari wa pa poutari rupne ka poutari a= a=",
"sekor haweoka kor",
"wa kusu a= sitoma",
"yao usat p u",
"kannare poknare a= kusu ne a= a= kannare",
"ene h_i a= hawean kor ekasi",
"i= a ene kusu sikatkore hemanta wa atce a= anakun wa ne h_ike yupihi",
"kumi kunne us",
"a= opaye mintar kuni sorekusu sinrit unuutari",
"=an corpok puyar asinuma ka hacir un w_a",
"te nimaraha utar_ ta",
"cip ani awosma or_ orano kamuy ta tono ta a= h_ine rura Iskar =an putu i=",
"us kunne kumi",
"mintar sorekusu kuni a= unuutari opaye sinrit",
"hacir asinuma ka w_a un corpok puyar =an",
"utar_ te nimaraha ta",
"rura Iskar putu i= ta ani cip tono =an h_ine kamuy or_ ta awosma a= orano",
"a= h_i hine oro macihi sap orano pakkay =an ta aca a=",
"onumanipe =an ne na kus",
"orano matnepoho nea a=",
"nen nea koysoytak orano nen i= nispa",
"unu a= earkinne",
"h_ine poru an",
"SITE eywanke pakno ki pa onne a= pa",
"kar pirka a= a= ep ep poronno usa a= wa",
"wa kor apepasuy ror_ ta a wa",
"konto hine opitta aynu uwekarpa ora",
"an rek a rek kor hi ta patek a",
"yakun ne eoripak sorekusu po ya a= yakun ki arpa",
"yemik i= yemik setautar i=",
"i= ki koyki kor",
"ne =an hike okay pe",
"rapokke ora isam kuri tek hine pan",
"tak kem wa noski un pa kotan yakun turse hopuni kotan",
"uni ruwe wa hine =an ta =an orano ne arki a= arki",
"wa okay erampewtek pe ne a= h_i ne ka a= an ene no iki ru",
"ani cip =an suy paye konto nimara h_ine",
"ramu a a= wa ruwe p kunak siran ne ratcitara ne",
"tura hine inne i= utar",
"kor wa ari kotan paye wa hine ta imak pa",
"wa u sirki ki",
"ora konto hine kay a= rawpeka",
"a= yaykoomap",
"a= arsoke aca an",
"e= yupihi anakne e= saha",
"a= coypep kouk anakne utar",
"sirokane makiri kocupu sorekusu ceppo a= arke",
"yaykorpare kewtum iruska a=",
"a= tomam kusu oahup nukar tum h_i siri",
"siknure yan i=",
"a= nurappa wa onautari a=",
"sorekusu ka sak menoko pe a= sak ka apa kus_ a= ne irwak orano",
"akus inkar konto suy rari kasi =an hine soyne =an h_ine cape ne osi",
"ahupte yak pirka",
"korka cotca i= ki",
"ki a= ruska ka kor",
"nay apkas =an yakun kusu ne ruwe nep pe turasi tan an",
"somo kuca inkar =an omanan w_a ka okari =an ki yak",
"pa kus sekor a= p utar hawokay yupi ne",
"tapne tapne",
"=an wa onnekaspa tane",
"ruwe mokor ka wa ne an ene",
"hinak wa eramutuy =an rawosma a=",
"cise pirkano kar a= onnay ka",
"=an sekor kor itak",
"poutari cip wa poro ore",
"isam opitta ray =an ne a= kus w_a",
"an ka w_a an ka sinki onne tane",
"ene h_i hawean",
"enune yakun",
"inkar kor u =an",
"ruwe ne an ne pe wano anakne sirki te somo neno an",
"ta sinen wenkur kotan kes okkaypo an",
"taniun wa",
"=an ta emko h_ine paye Iskar emko",
"a= ya kor son utar ne tumam nennen iki kor an",
"wa anakne ne cironnup a= asinuma",
"ene ene =an humi an =an kor mismu an",
"a= sorekusu hekote nispa e= tura a= nankor karku yakka",
"okay as wa",
"kar a= wa w_a ahun konci =an",
"pakno annoski uwenewsar =an =an an kor",
"orowa munnuwe wa",
"p a sine ne an =an a= ipone hine p",
"sirpeker ta wa oro",
"easir orowa yaykata wa ka ipe",
"kusu aeyayramekotep ne okay konto yakka pe nep ne",
"=an sinot kor ta akusu or_ nay an sineanta =an",
"sap ne h_ine ruwe orap =an hine Iskar a=",
"ta upipi wa okake upipi an isam =an pa",
"ora ona ene hawean h_i a=",
"wa iruska anak wano kamuy te opitta",
"a= sinasina apa",
"h_ine san a turi turi a or_ ta maciya ciyehe h_ine",
"p anakne suy pa hoppa ye pa coypep kunak kor tak",
"pa yaynu kus sekor =an",
"soynerusuy kusu h_i =an akus ora =an soyne",
"sekor ape ari hawoka kor pa",
"pasekurhopunire i= yak sekor ye a= kamuy sorekusu a= pirka onaha wa",
"kor kamuy ekasi nupuri a= kamuy nomi na",
]
incorrect_dataset = [



"ne ki ne ruwe somo kus =an ka p siknu",
"ka korka i= sekor i= opiwki ye",
"pa wa tura kor nina a=",
"ek wa wa akusu soyne",
"ne inaw a= wa roski piskan to ka ruwe ta oka",
"konto enonnoytak noyne hemtomaniwa ne sorekusu wa a=",
"putu Iskar kiyanne kur ta tan an",
"poronno pe a= ka kusu okkayo kor hekaci ne",
"a= coypep hene omare p wa eywanke omare hene sutketusi",
"kusu a= yakka ne i= rayke ne kusu ray =an yakka",
"wenhuraha a= ka kamuy'utar ne yakka usitomare wa",
"ye mukka a= pe p neno a= sirkooterke nani ne yak isam wa",
"pa h_ine ta wa rewsi =an arki ruwe =an inne ne =an ritur_ h_ine ora",
"kor ki an ene sekor hawean =an anak orano ruwe h_i",
"=an eci= suke wa okake kusu ipere yaykotuyasi a= ta yak",
"menoko eramiskari ineapkusun a= ne wa ka yuptek y_a siran",
"anan w_a an epunkine p",
"orano nen kus rusuy wa siknure poka a= a= kar",
"or_ cepkoyki =an yakka ta or_ irama pet ta pet",
"ne sorekusu i= paye koonkami ruwe cis pa hine orano =an acautari a= kor",


#INCORRECT PT.2,
"arpa Yupet or_ ta kotan arpa ta orano =an akusu ayne =an",
"e= cironnup ruwe ne atusa ne",
"ya ne kamuy he",
"a= kor w_a =an e kinakar",
"akusu suke w_a =an ipere a=",
"a =an arpa =an kusu arpa a",
"suy suy kusu =an ora poro nay ne cepkoyki wa ar arpa =an",
"hinak nu a= cis hekaci a= wa haw a= sirka kor un ta kusu sapa anu",
"a= hine ohasituypa suke konto kasi =an ora wa",
"or orano a= kar mun ne an no kuni okari ka cise sak =an pirkano mintar muni",
"a= i= patek ye sekor oka a= korka ona kor =an unu",
"h_ine o supa a= su hine omare a= or hine a= e pakno a=",
"hoski siyokakuste a= ek ay",
"ney nukar sekor =an yaynu a= ta nankor ka",
"po a= hokuhu anakne eyaykopuntek",
"pet h_ine turasi paye =an",
"a= ta un cise",
"ne ya wakkata ya suke nina ne ki ne ya p",
"iki kane kor",
"inne utari p",
"noski wakka ruwe ne atuy pakno akusu rikin",
"somo pe ka ya ne ye kusu omanan ki a= yak =an nep",
"an kor wa orano kohepenpenu =an pa i= orano",
"a= a= koyairayke wa ekasihi",
"ne kusu ki ki akusu p",
"ruwe sikno wakka atuy rikin ne",
"hawean sekor kor",
"kusu an h_i orano kuneywa",
"pe hawean a rewsi ne oro ne okkaypo =an p ta sekor",
"nomi orowa a= mus sekor kamuy",
"oripak sorekusu pa h_ikeka",
"=an rusuy ruwe oka e ki no nep a= rusuy kor_ a= somo nep ne",
"an orano y_akne hine kotan ne nuyeotke ora ruwe okake hi a=",
"sekor kusu wa hawean",
"ukoekutkor",
"nukar kor a= ka hine son ney utar_ wa na",
"ki wa macihi ne eaykap a= yak nep ye kar yakka",
"ka an rapokke a= yupi poro sinna",
"ruyanpe wa orano nay poro an kor",
"ka wa onne ye siwtoutari a= isam tane pa yak ka h_ike a=",
"=an orano or_ tusir ta paye h_ine",
"no wa sak ka ipor",
"oka sinna ka sautari sinna a= =an yayramekotpa",
"kor ki ekimne",
"pe =an enka atuy oka ne h_ike ta oka",
"ne wa ne a= nep no yakka ki kosmat kar a= isam ri siri yakka nep",
"ani orano tasiro a= kiotuye wa =an",
"poutari sinrit nurappa yakka un a= or i=",
"a akus turi turi a Penanpe pis h_ine san ciyehe ta",

#PT.3 INCORRECT,
"ka ki korka nen somo i= epakasnu",
"yanke hine hine cip cip sirkote",
"sekor pa kusu =an yaynu",
"kane sorekus sekor",
"kor kuca sorekusu a= pa ukewehomsu pa arki yuputari =an ta or_ orano",
"soy ta ka okkaypo utarpake an",
"ape sitoma arpa sam orano p ta =an a= ka",
"sekor orano kusu hawean h_i",
"sekor ki hawoka sonno",
"hawean kane onaha sekor ki a= wa",
"hawean sekor kor",
"kane un utar wa pa Yupet putu tap wa ne topattumi",
"uk a= ne kosinninu orano pe a= wa san an p kor h_ine h_ike kasi mikemike a",
"saha pon suke wa a= i= koyyani",
"sorekus a= ka pirkakuronnere a= unuhu",
"hawean i= yan kor sekor siknure",
"siri sumawne nukar a= wa apunno",
"ipe somo no antehoku a= ki ka",
"a= wa upsoro sanke a= sirokane pisakku",
"wa orowa",
"ne ka honkor_ ruwe",
"siri ne sekor yaynu w_a =an",
"oka kor paraparak =an a= suy h_e hawe nu kor suy ki a= saha iruka tu re",
"ramu an pe ne ne wa a= kuni ruwe usu",
"wa i= isimne utari tura a= h_ine utar ora =an rewsioka",
"nu# ek hekote hine koterke i= ayne ye orano p i= a=",
"yak pirka pa humneani oari",
"kor hawean sekor",
"nanu oro ka hi a= erampewtek",
"hawean hawas h_ine h_ine sekor",
"an ora a= ossike ta",
"cise kocaranke kor a= ka kamuy",
"ne pe an w_a yakun ray",
"ne a= ye ruwe sekor aynu un ne Kusur usi a=",
"poro ki si an hine ka otuye sonno cise pakno eun",
"ne wa tapne kusu a= a= rayke ne e= ne kusu ruwe kane yak wa ye",


#CORRECT
"nea sine cise imakakehe ekimne wa inne kotan an siri a= nukar kor_",
"ene itak h_i",
"pon a= yupi an poro a= yupi an",
"sapanpe",
"i= koterke ora suy arpa ranke kor oka =an",
"tapne kane ne ruwe ne sekor",
"a= tura kane i= tura kane wa",
"nina ne ya ki oraun",
"un-nispa rera wen kusu somo itak hine sine-nispa ne yakka hopuni",
"konto a= turesihi pon a= yupi a= kore."
"kakkok hosipi akusu",
"situriri =an w_a yaysinire =an ruwe ne wa",
"sekor hawean =an akus",
"makan okay pe puyar kari soy a= o",
"tapne ne hi somo a= ye no",
"sorekus_ a= eykoytupa p po ne a korka",
"sekor hawean =an kor ahun =an",
"ora okake anakne a= unuutari opitta a= ronnu wa",
"sekor kane hawoka kor",
"ray he ne ya",

#CORRECT PT. 2
"hetak tunasno suke =an wa ipe =an",
"sorekusu yaykurkata cis a cis a hikeka",
"cis a cis a kor a= kor huci hawean h_ine ora",
"wenkur kopoyke ussiw kopoyke a= kor son ki hi ka a= eyam",
"asinuma anak nep ka sine p ka a= uk ka somo ki no san =an korka",
"a= turesihi sorekusu makanak an =an wa ene i= siknure ruwe ne ya a= eramiskari kusu",
"somo ene an wen puri a= ki kus ne kusu",
"orowa ror_ ta arpa =an w_a",
"ray wa isam pe",
"sorekusu kamuy ne kusu koraci an okkayo hekaci a= kor orano",
"oraun nea aep sorekusu etuhu karkar",
"tap neno tap neno a= eywanke p ne",
"kuca or_ ta arpa =an rusuy",
"nea kamuy osirpici hine ape etok ta citursere",
"kotankonnispa utarehoski wa uhorippare pa sorekusu ki rok ayne",
"ki rapokke a= ona onne  a= kor son utar_ rupne wa",
"asinuma pon a= saha a= ewtanne kus ne",
"ahun =an h_ine a= yupi eun",
"sorekus nea wenkur okkaypo earkinne ison cikasnukar wa",
"a= uk ka somo ki kusu",
"sorekusu a= eramuanka",
"tapne kane ne ora kanna kamuy ",
"os soyene =an",
"sorekusu a= turesi siknu wa a= nukar siri ene an",
"oar isam h_ine",
"akusu orowa suy",
"orano kotan kor utar ikoytupa pa",
"i= kocaranke hawe ne kusu hosipi =an w_a","i= kocaranke hawe ne kusu hosipi =an w_a",
"kakkok hosipi akusu",
"situriri =an w_a yaysinire =an ruwe ne wa",
"sekor hawean =an akus",
"makan okay pe puyar kari soy a= o",
"tapne ne hi somo a= ye no",
"sorekus_ a= eykoytupa p po ne a korka",
"sekor hawean =an kor ahun =an",
"ora okake anakne a= unuutari opitta a= ronnu wa",
"sekor kane hawoka kor",
"ray he ne ya",

#CORRECT PT. 3
"isitoma =an pe ne kus ",
"orano ene a= kor huci a= kor ekasi ene hawean h_i",
"os suy ionane kamuy ne noyne an poro horkew ran hine",
"neun oka =an katu an yakka",
"oraun pis ta sap =an suy ki a ruwe ne akus",
"ipe =an akusu",
"oro ta e= an hawe ne hike makanak ne a= esina",
"kuca soy ta pon nay pirka pon nay ka an",
"a= yupihi nisatta ne an ciki iteki ekimne no",
"sekor kane haweoka kor i= koonkami pa",
"kotan kor_ nispa ne yakka ene hawean h_i",
"pirka suke e= ki wa",
"aynu eperay pa wa ki hine ne ya an wa pirka p ray ne yakne",
"yaytuytuye pekor iki",
"makanak ki ukuran mokor ka a= etoranne wa hotke =an kor hinak un aynu haw a= nu",
"p a= kor akihi",
"korka a= erampewtek pe anakne",
"u tu uturuhu",
"konto suke =an w_a amam poronno a= supa wa a= taktaku wa",
"kotan kor utar_ ne yakka sorekus_ inne kotan ne kusu",
"a= onaha ka i= hoppa wa isam okake ta",
"hat punkar hat cise corpokke a= kar wa",
"sorekusu asuru as pa kor oka yak a= ye h_i kus",
"orano konto paye =an h_ine oro ta mata epitta an cise or_ ta paye =an",
"kotan un nispautar nep ka kar kor",
"iteki i= epotara a= acautari ki yak pirka",
"eani poka e= siknu yak a= onautari santeke ne situri na",
"poeykoytupa =an kamuy or_ ta ki kusu",
"onne =an ruwe ruwe ne",
"Iskar emko wa topattumi an wa oro ta a= e= kay wa sinot =an",
"a= kor huci eun a= ye akusu",
"kopan hikeka a= ye ayne mina tura",
"ene pon menoko a= pa wa",
"konto seta utar wenkoykikar wa",
"orano a= yuputari iokunnure pa iokunnure",
"hawe ne ciki iwak pa ciki ipe pa oraun",
"sekor hawean kor kore siri a= nukar h_i anak",
"a= hunara kusu omanan =an aynu ne wa",
"kotan uturu sorekus_ a= kor son utar a= apkaste sinne kusu ki pa wa",
"ene an pe a= ne ruwe ene an ne wa",
"sorekusu ineapkusun arikiki wa iki ya ka a= eramiskari",
"u nep aynuhu",
"a= eyaykopuntek korka",
"a= ne pa ruwe", 

]

# --------------- DATASET ENDS

class syntax_types:
    def __init__(self):
        
        self.PREFIXES = {'ku=', 'k=', 'e=', 'eci=', 'ci=', 'a=', 'i='} # [cite: 457, 458, 460, 461, 464, 477]
        self.SUFFIXES = {'=an', '=as', '=yan'} # [cite: 456, 465, 540]
        
        self.CASE_PARTICLES = {'ta', 'or', 'or_', 'or_ta', 'un', 'eun', 'ekasi', 'ani', 'ka', 'wa', 'w_a', 'pes', 'enom', '_ta', 'kasi'} # [cite: 460, 462, 472, 474, 484, 520, 522]
        
        self.CONJ_PARTICLES = {'kus', 'kusu', 'kus_', 'hine', 'h_ine', '_hine', 'yakka', 'yakne', 'ayne', 'ciki', 'kor', 'kor_', 'wa', 'w_a', 'ike', 'tekte', 'newa', 'iki', 'korka'} # [cite: 456, 457, 463, 468, 471, 476, 581, 659]
        
        self.DISCOURSE_MARKERS = {'ora', 'orano', 'awa', 'akusu', 'akus', 'akus_', 'aige', 'aike', 'oraun', 'sorekusu', 'sorekus_'} # [cite: 459, 461, 468, 469, 528, 568, 640]
        
        self.FINAL_PARTICLES = {'na', 'ya', 'y_a', 'h_i', 'h_ike', 'h_ikehe', 'ruwe ne', 'kuni ne', 'sir ne', 'siri', 'manu', 'hawe'} # [cite: 460, 469, 471, 485, 888, 901]
        
        self.NOMINALIZERS = {'p', 'pe', 'ruwe', 'h_i', 'h_ike', 'peke', 'kur', 'katu', 'hawe', 'siri', 'i'} # [cite: 456, 463, 469, 483, 763]
        
        self.QUOTATIVES = {'sekor', 'ari'} # [cite: 457, 469]
        
        self.GENERAL_PARTICLES = {'ka', 'ne', 'tap', 'neno', 'anak', 'anakne', 'patek', 'kor'} # [cite: 456, 467, 469, 486]
        
        self.COPULAS = {'ne'} # [cite: 456, 460]
        
        self.NEGATIONS = {'somo', 'isam', 'shomo', 'eaykap', 'iteki', 'teki', 'sak'} # [cite: 456, 467, 512, 517, 765, 904]
        
        self.AUXILIARY_VERBS = {'ki', 'an', 'oka', 'anu', 'pa', 'rusuy', 'easkay', 'eaykap', 'kor', 'nisa', 'ro', 'a'} # [cite: 456, 460, 473, 512, 521]
        
        self.DEMONSTRATIVES = {'tan', 'toan', 'neya', 'nea', 'toya', 'tanpe'} # [cite: 462, 567, 681]
        
        self.PLURAL_INDICATORS = {'utar', 'utari', 'pa', 'utar_'} # [cite: 458, 466, 495, 511]

        self.SINGULAR_VERBS = {
            'arpa': 'paye', 'oman': 'paye', 'ek': 'arki', 'an': 'oka',
            'san': 'sap', 'ran': 'rap', 'yan': 'yap', 'rikin': 'rikimpa',
            'ahun': 'ahup', 'asin': 'asip', 'rayke': 'ronnu', 'raige': 'ronnu',
            'uk': 'uyna', 'a': 'roskiy', 'as': 'ros', 'hesse': 'hessepa',
            'hopuni': 'hopumpa', 'kus': 'kuspa', 'hemesu': 'hemesupa'
        } # [cite: 459, 465, 468, 475, 476, 496, 566]
        
        self.PLURAL_VERBS = {v: k for k, v in self.SINGULAR_VERBS.items()}
        self.PLURAL_VERBS.update({'okay': 'an', 'payeoka': 'arpa', 'rewsioka': 'rewsi'}) # [cite: 549, 568]
        self.NOUNS = {
            'inaw',           # [cite: 460]
            'Iskar',          # [cite: 462]
            'putu',           # [cite: 462]
            'okkayo',         # [cite: 463]
            'hekaci',         # [cite: 463]
            'coypep',         # [cite: 464]
            'sutketusi',      # [cite: 464]
            'kamuy',          # [cite: 466]
            'mukka',          # [cite: 467]
            'aynu',           # [cite: 558]
            'menoko',         # [cite: 471]
            'cise',           # [cite: 485]
            'pet',            # [cite: 474]
            'acautari',       # [cite: 475]
            'Yupet',          # [cite: 476]
            'kotan',          # [cite: 476]
            'atusa',          # [cite: 477]
            'cironnup',       # [cite: 477]
            'nay',            # [cite: 482]
            'sapa',           # [cite: 483]
            'sirka',          # [cite: 483]
            'cis',            # [cite: 483]
            'haw',            # [cite: 483]
            'mintar',         # [cite: 485]
            'mun',            # [cite: 485]
            'ona',            # [cite: 486]
            'unu',            # [cite: 486]
            'su',             # [cite: 487]
            'hokuhu',         # [cite: 490]
            'wakka',          # [cite: 496]
            'atuy',           # [cite: 496]
            'ekasi',          # [cite: 499]
            'okkaypo',        # [cite: 504]
            'mus',            # [cite: 505]
            'son',            # [cite: 511]
            'macihi',         # [cite: 512]
            'yupi',           # [cite: 513]
            'ruyanpe',        # [cite: 514]
            'siwtoutari',     # [cite: 515]
            'tusir',          # [cite: 516]
            'ipor',           # [cite: 517]
            'sautari',        # [cite: 518]
            'ekimne',         # [cite: 519]
            'enka',           # [cite: 520]
            'tasiro',         # [cite: 522]
            'poutari',        # [cite: 523]
            'sinrit',         # [cite: 523]
            'Penanpe',        # [cite: 524]
            'pis',            # [cite: 524]
            'ciyehe',         # [cite: 524]
            'cip',            # [cite: 526]
            'yuputari',       # [cite: 529]
            'kuca',           # [cite: 529]
            'utarpake',       # [cite: 530]
            'ape',            # [cite: 531]
            'sam',            # [cite: 531]
            'saha',           # [cite: 538]
            'unuhu',          # [cite: 539]
            'antehoku',       # [cite: 542]
            'ipe',            # [cite: 542]
            'sirokane',       # [cite: 543]
            'pisakku',        # [cite: 543]
            'upsoro',         # [cite: 543]
            'nanu',           # [cite: 553]
            'ossike',         # [cite: 555]
            'Kusur',          # [cite: 558]
            'poho',           # [cite: 564]
            'cape',           # [cite: 567]
            'cisekonnispa',   # [cite: 571]
            'mippoutari',     # [cite: 574]
            'kanto',          # [cite: 579]
            'onaha',          # [cite: 585]
            'sake',           # [cite: 586]
            'nispa',          # [cite: 586]
            'kewtum',         # [cite: 588]
            'tomot',          # [cite: 592]
            'matkaci',        # [cite: 595]
            'tekehe',         # [cite: 595]
            'rek',            # [cite: 596]
            'rerar',          # [cite: 596]
            'kotankonnispa',  # [cite: 603]
            'sikehe',         # [cite: 605]
            'etuhu',          # [cite: 605]
            'kami',           # [cite: 607]
            'kem',            # [cite: 616]
            'tumi',           # [cite: 616]
            'inawcipa',       # [cite: 620]
            'po',             # [cite: 621]
            'ikutaspa',       # [cite: 623]
            'turep',          # [cite: 631]
            'amip',           # [cite: 719]
            'matnepoho',      # [cite: 637]
            'ku',             # [cite: 643]
            'karip',          # [cite: 646]
            'mataki',         # [cite: 650]
            'supuya',         # [cite: 650]
            'emus',           # [cite: 805]
            'upas',           # [cite: 807]
            'seta',           # [cite: 807]
            'kemeyki',        # [cite: 812]
            'toyta',          # [cite: 812]
            'hat',            # [cite: 842]
            'punkar',         # [cite: 909]
            'suwop',          # [cite: 895]
            'iwor',           # [cite: 895]
            'sisam',          # [cite: 895]
            'puri',           # [cite: 895]
            'ketusi',         # [cite: 899]
            'tomo',           # [cite: 899]
            'kina',           # [cite: 900]
            'rataskep',       # [cite: 900]
            'puyar',          # [cite: 690]
            'kosonte',        # [cite: 890]
            'sintoko',        # [cite: 712]
            'patci'           # [cite: 712]
        }
        
        self.VERBS_EXTENDED = {
            'siknu',          # [cite: 456]
            'opiwki',         # [cite: 457]
            'ye',             # [cite: 457]
            'nina',           # [cite: 458]
            'tura',           # [cite: 458]
            'soyne',          # [cite: 459]
            'roski',          # [cite: 460]
            'enonnoytak',     # [cite: 461]
            'omare',          # [cite: 464]
            'rayke',          # [cite: 465]
            'usitomare',      # [cite: 466]
            'sirkooterke',    # [cite: 467]
            'rewsi',          # [cite: 468]
            'hawean',         # [cite: 469]
            'suke',           # [cite: 470]
            'ipere',          # [cite: 470]
            'yaykotuyasi',    # [cite: 470]
            'siran',          # [cite: 471]
            'eramiskari',     # [cite: 471]
            'epunkine',       # [cite: 472]
            'kar',            # [cite: 473]
            'siknure',        # [cite: 473]
            'cepkoyki',       # [cite: 474]
            'koonkami',       # [cite: 475]
            'kinakar',        # [cite: 479]
            'anu',            # [cite: 483]
            'nu',             # [cite: 483]
            'ohasituypa',     # [cite: 484]
            'siyokakuste',    # [cite: 488]
            'nukar',          # [cite: 489]
            'yaynu',          # [cite: 489]
            'kohepenpenu',    # [cite: 498]
            'koyairayke',     # [cite: 499]
            'nomi',           # [cite: 505]
            'nuyeotke',       # [cite: 508]
            'ukoekutkor',     # [cite: 510]
            'kiotuye',        # [cite: 522]
            'nurappa',        # [cite: 523]
            'epakasnu',       # [cite: 525]
            'yanke',          # [cite: 526]
            'sirkote',        # [cite: 526]
            'ukewehomsu',     # [cite: 529]
            'sitoma',         # [cite: 531]
            'topattumi',      # [cite: 536]
            'kosinninu',      # [cite: 537]
            'koyyani',        # [cite: 538]
            'pirkakuronnere', # [cite: 539]
            'reska',          # [cite: 598]
            'sikaosomare',    # [cite: 601]
            'epirka',         # [cite: 715]
            'hopunpare',      # [cite: 575]
            'cotca',          # [cite: 575]
            'easirkar',       # [cite: 578]
            'oyki',           # [cite: 772]
            'otke',           # [cite: 573]
            'mire',           # [cite: 719]
            'uhuyka',         # [cite: 734]
            'kouhuyka',       # [cite: 734]
            'tususke',        # [cite: 633]
            'nukare',         # [cite: 640]
            'inkar',          # [cite: 641]
            'iwak',           # [cite: 642]
            'osurpa',         # [cite: 705]
            'hosipi',         # [cite: 782]
            'ukoyki',         # [cite: 655]
            'eokok',          # [cite: 656]
            'itak',           # [cite: 657]
            'kopan',          # [cite: 666]
            'rura',           # [cite: 669]
            'satke',          # [cite: 669]
            'hepokiki',       # [cite: 677]
            'hoppa',          # [cite: 622]
            'sinot',          # [cite: 680]
            'kokopan',        # [cite: 680]
            'kay',            # [cite: 693]
            'omap',           # [cite: 694]
            'kocaranke',      # [cite: 695]
            'racitkere',      # [cite: 701]
            'ewtanne',        # [cite: 653]
            'eyaykamuynere',  # [cite: 900]
            'situri',         # [cite: 901]
            'koysoytak',      # [cite: 903]
            'pakkay',         # [cite: 903]
            'ahupte',         # [cite: 904]
            'tuye',           # [cite: 888]
            'ikipa',          # [cite: 733]
            'mokor',          # [cite: 890]
            'mina',           # [cite: 890]
            'nise',           # [cite: 892]
            'huraypa',        # [cite: 892]
            'komuy',          # [cite: 892]
            'koypuni',        # [cite: 887]
            'asuru',          # [cite: 799]
            'awosma'          # [cite: 888]
        }

        
        self.MODIFIERS = {
            'piskan',         # [cite: 460]
            'poronno',        # [cite: 463]
            'nani',           # [cite: 467]
            'inne',           # [cite: 468]
            'yuptek',         # [cite: 471]
            'hoski',          # [cite: 488]
            'pirkano',        # [cite: 485]
            'kuneywa',        # [cite: 503]
            'ar',             # [cite: 482]
            'suy',            # [cite: 482]
            'sinna',          # [cite: 513]
            'wen',            # [cite: 466]
            'sonno',          # [cite: 533]
            'pon',            # [cite: 538]
            'apunno',         # [cite: 541]
            'iruka',          # [cite: 547]
            'hure',           # [cite: 596]
            'tanne',          # [cite: 596]
            'pirka',          # [cite: 604]
            'tunas',          # [cite: 898]
            'ratcitara',      # [cite: 900]
            'tu',             # [cite: 547]
            're',             # [cite: 547]
            'iwan',           # [cite: 875]
            'oasi',           # [cite: 655]
            'kosneno',        # [cite: 583]
            'opitta',         # [cite: 683]
            'pokor',          # [cite: 577]
            'ruyno',          # [cite: 744]
            'tuyma',          # [cite: 887]
            'moyono',         # [cite: 887]
            'teeta'           # [cite: 896]
        }

        self.PRONOUNS_AND_AFFIXES = {
            'asinuma',        # [cite: 577] First person singular pronoun
            'aoka',           # [cite: 890] First person plural pronoun
            'eani',           # [cite: 910] Second person singular pronoun
            'ecioka',         # [cite: 893] Second person plural pronoun
            'ineapkusun',     # [cite: 471] Interrogative/Indefinite
            'nen',            # [cite: 473] Who / Someone
            'nep',            # [cite: 497] What / Something
            'hunak',          # [cite: 890] Where
            'hemanta',        # [cite: 656] What
            'makanak'         # [cite: 627] How
        }
# ------------- End of SYNTAX_TYPES defining

grammar_lookup = syntax_types()

# ------------- start of CLEANING_LOOP 
def cleaning_loop(correct_dataset): # given data from correct_dataset, call function "cleaning_loop"
    for index, sentence in enumerate(correct_dataset): # go through every line in correct_dataset 
        cleaned_text = sentence.lower().strip() # make all text lowercase and without spaces
        pattern = r"[^a-zA-Z\s=_']" # remove anything other than a-z, A-Z, ', =, and _
        cleaned_text = re.sub(pattern, "", cleaned_text) # use the removal library to replace cleaned_text with a CLEANED cleaned_text
        cleaned_text = cleaned_text.split() # split the text back up into words
        correct_dataset[index] = cleaned_text # replace in each index the old sentences with new sentences
    return correct_dataset
result = cleaning_loop(correct_dataset) # result now equals the cleaned sentences
incresult = cleaning_loop(incorrect_dataset) # incresult now equals the cleaned sentences for the incorrect dataset
#print(result)
#print(incresult)
# ------------ end of CLEANING_LOOP

def find_word_type(target_word, syntax_instance): # function "find_word_type" takes two thihngs: the target_word and the syntax_instance
    for bucket_name, word_set in vars(syntax_instance).items(): # syntax_instance is split up using vars to create bucket_name (syntax_types) and word_set ("blue", "Paris", "etc.")
        if target_word in word_set: # if the word we are looking at is in our syntax_types dataset, we deliver the (next line) bucket_name
            return bucket_name
    return "UNKNOWN" # if not, the word is set as "UNKNOWN"

### ok, now that we have the specific syntax type of each word, we need to use these tokens and teach the n-gram model. 

def build_trigram(token_list): # new function build_trigram takes in token_list, which is the specific word at location [i]. 
        frequencies[trigram_tuple] += 1 # every instance of that specific trigram is stored in "frequencies"
        return frequencies

def build_trigram_inc(token_list_inc): # new function "build_trigram_inc" does the exact same thing, except it uses the incorrect dataset and saves into "frequencies_inc"
    for i in range(len(token_list_inc) - 2):
        trigram_tuple_inc = (token_list_inc[i], token_list_inc[i + 1], token_list_inc[i + 2])
        frequencies_inc[trigram_tuple_inc] += 1
    return frequencies_inc

### this makes tuples of trigrams and counts how many there are
### now, as we have trigram_tuple, we need to match the bucket_name to token_list[i]


def fill_tuple_trigram(token_list): # function fill_tuple_trigram uses the specific word at position i, i+1, and i+2 to assign them particles using find_word_type.
    ftt = Counter()
    for i in range(len(token_list) - 2):
        tag1 = find_word_type(token_list[i], grammar_lookup)
        tag2 = find_word_type(token_list[i + 1], grammar_lookup)
        tag3 = find_word_type(token_list[i + 2], grammar_lookup)
        syntax_trigrams = (tag1, tag2, tag3)
        ftt[syntax_trigrams] += 1
    return ftt

#def fill_tuple_trigram_inc(token_list_inc): # function fill_tuple_trigram uses the specific word at position i, i+1, and i+2 to assign them particles using find_word_type.
 #   ftt_inc = Counter()
  #  for i in range(len(token_list_inc) - 2):
   #     tag1_inc = find_word_type(token_list_inc[i], grammar_lookup)
    #    tag2_inc = find_word_type(token_list_inc[i + 1], grammar_lookup)
     #   tag3_inc = find_word_type(token_list_inc[i + 2], grammar_lookup)
      #  syntax_trigrams_inc = (tag1_inc, tag2_inc, tag3_inc)
       # ftt_inc[syntax_trigrams_inc] += 1
   # return ftt_inc

# ----------- Trigram Area ---------------- #
def fill_tuple_bigram(token_list): # new function fill_tuple_bigram takes the words at position i and i+1 and assigns tags to them.
    ftb = Counter()
    for i in range(len(token_list) - 1):
        tag1b = find_word_type(token_list[i], grammar_lookup)
        tag2b = find_word_type(token_list[i + 1], grammar_lookup)
        bigrams = (tag1b, tag2b)
        ftb[bigrams] += 1 # bigrams_counter counts each instance of a bigram.
    return ftb

def check_sentence_probability(token_list, master_trigrams, master_bigrams):
    prob = 0.0
    num_trigrams = len(token_list) - 2
    total_log_prob = 0.0
    if len(token_list) < 3:
           return float('-inf')
    for i in range(len(token_list) - 2):
        tag1 = find_word_type(token_list[i], grammar_lookup)
        tag2 = find_word_type(token_list[i + 1], grammar_lookup)
        tag3 = find_word_type(token_list[i + 2], grammar_lookup)
        N = master_trigrams[(tag1, tag2, tag3)] + 1.0
        D = master_bigrams[(tag1, tag2)] + 18
        prob = N / D
        log_prob = math.log(prob)
        total_log_prob += log_prob
    final_score = total_log_prob / num_trigrams
    if final_score < -2.65:
        print("This is an incorrect sentence.")
    else:
        print("This sentence is correct.")
    return final_score

#should loop through the first and second word and assign tag1 and tag2, and then store those bigrams using Counter().

def check(syntax_trigrams, master_correct_counts): # function "check" takes syntax_trigrams and master_correct_counts, checking if the specific three-word tuple is found anywhere in master_correct_counts. 
    if syntax_trigrams not in master_correct_counts:
        print("This sentence is incorrect.")
    else:
        print("This sentence is correct.")

for sentence_list in correct_dataset: # for every sentence in the correct_dataset, the frequency of that sentence's tuples is stored in the master_correct_counts.
    sentence_frequencies = fill_tuple_trigram(sentence_list)
    master_trigrams += sentence_frequencies
    sentence_bigrams = fill_tuple_bigram(sentence_list)
    master_bigrams += sentence_bigrams


#OUTPUTTTTTTTTTTTTTTTt
print("==================== INCORRECT TEST SENTENCES ====================")

for sentence_list_inc in incorrect_dataset:
    sentence_str = " ".join(sentence_list_inc) if isinstance(sentence_list_inc, list) else str(sentence_list_inc)

    if sentence_str.startswith("nea sine cise"):
        print("\n==================== CORRECT TEST SENTENCES ====================\n")

    check_sentence_probability(sentence_list_inc, master_trigrams, master_bigrams)
# -------------------------- MODEL INFO

print(f"Learned {len(master_bigrams)} Bigrams and {len(master_trigrams)} Trigrams.")

start_time = time.perf_counter()

end_time = time.perf_counter()
latency_ms = (end_time - start_time) * 1000

print(f"Total Inference Latency: {latency_ms:.2f} ms")
