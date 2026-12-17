---
title: "Rješenje za održivost Otvorenog Koda (OS OpenSource)"
date: 2024-12-01T00:00:00-00:00
categories: [tech]
tags: [OS, OpenSource, Solution, Sustainability]
classes: wide
excerpt: "prijedlog za popravljanje OS"
---

LANG(jezik): Global(en-us) / [Local](https://infopedia.io/sr-latn/solution-to-opensource-sustainability/) (sr-latn-ba)  
Skraćeni članak: [medium/cfoss](https://medium.com/@borisdj/cfoss-as-a-solution-to-opensource-sustainability-soss-e890419d70d2){:target="_blank"}  

![/solution-to-opensource-sustainability](https://raw.githubusercontent.com/borisdj/borisdj.github.io/main/assets/images/solution-to-opensource-sustainability/OS2.jpg)

-- **Otvoreni Kod (*Open-Source*)** ([img](https://3dnature.com/downloads/open-source/){:target="_blank"}) je izuzetan koncept i pokret i odličan način da se softver učini dostupnijim i upotrebljivijim (pogledati [OS Inicijativu](https://opensource.org/){:target="_blank"}). Omogućava svima bolju dostupnost za testiranje, lakše nalaženje i ispravljanje grešaka. Istovremeno omogućava prijedloge i poboljšanja uz doprinose koristeći **PR** (*PullRequest*) na osnovu saradnje na GitHub-u. Ali u posljednje vrijeme taj model često ima svoje izazove i probleme zbog određenih poslovnih praksi. Neki čak kažu da je *OpenSource* [***narušen***](https://www.forbes.com/sites/adrianbridgwater/2019/11/11/is-open-source-broken/?sh=18721f5fd560){:target="_blank"}. Dakle, sljedeći prijedlog je pokušaj da se pronađe rješenje.  
Ali prvo da se pozabavimo sa dva glavna problema:

**1) Zavisnost od jedne osobe**  
&nbsp; Prvo pitanje je da čak i veliki projekti zavise uglavnom od jednog glavnog programera (samostalni akter) ili nekolicine značajnih saradnika. Istovremeno softverski paket ili program može imati nekoliko miliona korisnika, kako fizičkih tako i pravnih lica, koji se koriste u mnogim aplikacijama. Međutim, održavanje često postaje dugotrajno sa veoma visokim očekivanjima i praktično zahteva posao sa punim radnim vremenom.  
Ipak, na kraju se najviše oslanja na entuzijazam i dobru volju autora, jer nikada nema dovoljno donacija ili finansijske podrške velikih kompanija. Takođe, plaćena podrška obično ne funkcioniše i nije skalabilna, dok dobijati sredstva kao putem [OpenCollective](https://blog.opencollective.com/funds-for-open-source/){:target="_blank"} uvijek je teško.  
&nbsp; Takva dinamika onda stvara veliki pritisak i opterećenje na autora, što dovodi do sagorijevanja i napuštanja projekta ili on/ona postaje nedostupan iz bilo kog razloga (uključujući [zatvorsku kaznu](https://www.theregister.com/2023/02/15/corejs_russia_open_source/){:target="_blank"}).  
-- Ovo takođe predstavlja rizik za sve korisnike jer bi izgubili podršku bez lake zamene. Jedna dobro poznata situacija je bila [OpenSSL Heartbleed](https://heartbleed.com/){:target="_blank"} sigurnosna greška, a druga je [log4j](https://medium.com/readme/ghosts-of-log4j-open-source-vulnerabilities-confound-software-developers-e81b931560){:target="_blank"} ranjivosti. Takođe, dugoročno pitanje za razmatranje je [okvir upravljanja](https://stackoverflow.blog/2020/09/09/open-source-governance-benevolent-dictator-or-decision-by-committee/){:target="_blank"}. Zaključno, racionalno je da kompanije plaćaju Licencu, jer je u njihovom interesu da imaju bolje osiguranje za dugoročnu podršku LTS - *Long Term Support*. Selekcija/opstanak je dio procesa evolucije softvera. Ako projekat prevaziđe okvire hobija, on ili propada ili dobija odgovarajuću podršku i finansiranje.

**2) Korporativna Eksploatacija**  
&nbsp; Druga briga je da velike korporacije značajno profitiraju od većeg dela OS softvera, dok vraćaju vrlo malo ili uopšte ništa. Oni uzimaju na desetine OS softvera i inkapsuliraju ga u komercijalnu vlasničku aplikaciju, a neki od njih ostvaruju ogromne prihode. Što je kao takvo u redu, ali bi trebalo da postoji način da oni plate svoj pošten udio inženjerima koji stoje iza tih projekata.  
-- *Kategorički imperativ* ([**moralne implikacije**](https://dev.to/degoodmanwilson/open-source-is-broken-g60){:target="_blank"}) u ovom slučaju bi oni koji najviše profitiraju trebalo da vrate nešto od sve vrijednosti koju dobijaju svojim poslovanjem u industriji ([Pareto](https://en.wikipedia.org/wiki/Pareto_principle){:target="_blank"} princip u poslovnom modelu). Ne možemo samo da koristimo otvoreni kod, a da ignorišemo troškove, umjesto toga, svi bi trebali preuzeti odgovornost i promijeniti kulturu rada prema [održivosti](https://techcrunch.com/2018/06/23/open-source-sustainability/){:target="_blank"} pristupačnosti i mogućnosti pregleda.

**Objašnjenje modela**
&nbsp; Jedna konstruktivna ideja koja dobija na snazi je da softver bude uglavnom besplatan, i da izvorni kod ostane otvoren. „Uglavnom besplatno“ znači nulte troškove za većinu (90%+) korisnika, kao što su oni sa godišnjim bruto prihodom ispod određene granice, npr 500 hiljada ili 1 milion dolara. U suštini, ovaj pristup odražava strategiju [**Dvojnog licenciranja**](https://duallicensing.com/){:target="_blank"}.   
&nbsp; Nazvao sam model **cFOSS** - ***conditionally Free and OpenSource Software*** (Uslovno Besplatan i Otvorenog Koda Softver)*, relativno dopustljiv tip licence sa blago prinudnim finansiranjem (specifičan OS Protokol). Imajte na umu da ovo nije poput 'Dostupnog koda' (*Source Available*) koji u suštini dozvoljava samo čitanje koda i ništa drugo, skoro [besmisleno](https://keygen.sh/blog/source-available-is-meaningless/){:target="_blank"}.  
Umjesto toga, **Otvorenost** se zadržava uz slobodu korišćenja koda, njegovog modifikovanja i distribucije kao zavisnog paketa ([OS ​​termin](https://danb.me/blog/why-open-source-term-is-important/){:target="_blank"} je važan).  
&nbsp; Ovo omogućava [održivost](https://thenewstack.io/this-week-in-programming-a-manifesto-for-sustainable-open-source-development/){:target="_blank"} i osigurava da projekat opstane na dugi rok. To daje dobre podsticaje i stvara samopojačavajuću pozitivnu petlju ohrabrujući korisnike da daju doprinoso unapređenjem koda. Pored toga, kompanije koje bi plaćale treba da imaju jednostavne progresivne nivoe cijena (zasnovane na broju zaposlenih programera ili neke druge metrike). Čak ni najviši nivo ne bi trebalo da bude preskup, da bi bio lako prihvatljiv trošak za takve kompanije. Na primer, nivoi mogu biti u rasponu od nekoliko stotina do nekoliko hiljada godišnje u vidu pretplate, ili alternativno da takođe imaju opciju trajne licence. Redovno finansiranje bi takođe omogućilo model nagrađivanja značajnih saradnika koji imaju puno komita koda.  
Takođe prilikom postavljanja cijena izbegavajte iznose kao što je 999, koristite zaokružene brojeve, 1000 je dovoljno. Pored toga, možete razmisliti o prihvatanju **Bitkoina** za plaćanja, u skladu sa principima *Novac otvorenog koda* (pročitajte prethodne postove na blogu).  

-- Moglo bi se tvrditi da će dugoročno, sav softver imati tendencije (konvergiranje) prema tome da postane open-source, na jedan ili drugi način. Razlog je jer cFOSS kao poslovni model ima nekoliko prednosti u poređenju sa zatvorenim kodom. To uključuje bolju distribuciju, besplatne licence koje podstiču usvajanje odozdo prema gore, besplatni marketing, itd. Sve više dominira razvojem softvera zbog svoje prilagodljivosti, sigurnosti kroz transparentnost i isplativosti. Možemo to formulisati na način [OS je pobedio](https://aaronstannard.com/sustainable-open-source-software/){:target="_blank"}. Sa motom MOSA – „Make Open Source Awesome again” (vizija saradnje i inovacija, pristupačna i prijatna).  
Za skeptike da dodamo kako kritika bez efikasnog rješenja nije ni korisna ni opravdana. 

&nbsp; Cijela ideja je da postoje 2 kategorije licenci za OS projekte u zavisnosti od težine održavanja:  
1) Prva grupa bi bila potpuno besplatna ([MIT, Apache, BSD](https://opensource.stackexchange.com/questions/11109/what-are-the-practical-differences-between-mit-apache-and-bsd-licenses){:target="_blank"} itd), uglavnom za manje projekte koji ne zahtijevaju značajno vrijeme i trud. Nakon prvobitnog razvoja, kasnije bi bila potrebna samo povremena ažuriranja.  
2) Drugi tip **cFOSS** za veće i složenije projekte gde postaje teret za programere. I ako je potrebno, trebalo bi ih ohrabriti da pređu na ove vrste licenci, a takođe i projekti koji su od početka napravljeni na takav način zaslužuju da budu prihvaćeni od strane OpenSource zajednice. Naravno, u situacijama kada je došlo do promjene svako može da odvoji poslednju potpuno besplatnu verziju i nastavi da je održava sam, ali treba imati na umu da to nije lak poduhvat.  

&nbsp; Vrijedi spomenuti razliku između kampova 'Free-Libre(Slobodno)' i 'Free-Besplatno kao u pivu' ([**FLOSS and FOSS**](https://www.gnu.org/philosophy/floss-and-foss.en.html){:target="_blank"} filozofija) je da se prva fokusira uglavnom na slobodu, ali ne podrazumijeva da nema cijenu u svim okolnostima (nije [crno-bijelo](https://nadh.in/blog/open-source-is-not-broken/){:target="_blank"}).  
&nbsp; Još jedan zanimljiv pristup je Otvorena Osnova *OpenCore* koji u suštini ima osnovni projekat potpuno besplatan, ali se neke premium funkcije plaćaju. Lično nisam ljubitelj takve strukture i radije bi zadržao projekat kao jedinstven – u skladu sa [KISS](https://en.wikipedia.org/wiki/KISS_principle){:target="_blank"} principom. Međutim, ne bih imao ništa protiv da ga drugi koriste, sve dok je osnovna komponenta potpuno funkcionalna za više od polovine redovnih slučajeva upotrebe. Ipak, uvijek možete istražiti ideje o [OS monetizaciji](https://www.scaleway.com/en/blog/how-to-monetize-your-open-source-project/){:target="_blank"} - [najbolje platforme](https://blog.stackademic.com/the-best-platforms-for-monetizing-your-open-source-projects-in-2024-2025-1b7803ea5bc9){:target="_blank"} i pronaći zanimljive priče.  

Neki značajni primjeri projekata sa tipom cFOSS licence ili sličnim dizajnom:  
-- [*ImageSharp*](https://github.com/SixLabors/ImageSharp){:target="_blank"}, -- [*MathParser*](https://github.com/mariuszgromada/MathParser.org-mXparser){:target="_blank"}, -- [*QuestPdf*](https://www.questpdf.com/){:target="_blank"}, -- [MediatR](https://github.com/LuckyPennySoftware/MediatR){:target="_blank"};  
-- [**EFCore.BulkExtensions**](https://github.com/borisdj/EFCore.BulkExtensions){:target="_blank"} - lična vodeća biblioteka (ovaj blog post je izrastao iz sage o Bulk-u)  
' (Besplatna licenca zajednice pokriva većinu slučajeva, samo je kompanijama sa godišnjim prihodom od milion i više dolara potrebna komercijalna)

Više sistemski pristup bi bio da bude nekoliko fondacija koje bi prikupljale donacije za popularne, potpuno besplatne projekte, pa čak i vršile naplatu za plaćene cF licence od velikih kompanija, a zatim distribuirale sredstva održavaocima.  
[Github sponzori](https://github.com/sponsors){:target="_blank"} je jedan primjer ovog modela uopšte, ali trenutno ne vidim da ima veliku popularnost niti značajan uticaj. A u Microsoft ekosistemu postoji [.Net fondacija](https://dotnetfoundation.org/){:target="_blank"} koja bi trebalo da radi slično, ali na kraju nisu uradili apsolutno ništa (nula finansiranja), tako da postoje samo kao ime na papiru.

&nbsp; Konačno, preporuka za svakoga bi bila da nađu projekat koji ih zanima, a da im je takođe potreban i koristan, i da mu odvoje malo slobodnog vremena. Uvijek postoji potreba da se pomogne oko otvorenih pitanja, da se poboljša dokumentacija i primjeri, da se naprave testovi, rješavaju problemi, dodaju nove funkcionalnosti i ostali načini doprinosa. Kasnije, ako imate problem/ideju, napravite svoj projekat potpuno FOSS, a nakon nekoliko od njih jedan bi mogao postati cFOSS ili ga postaviti kao takvog od početka.  
&nbsp; Pravilo bi moglo biti da 1 od 3 do 5 projekata može biti dovoljno značajan da ima cFOSS, dok bi drugi bili u potpunosti FOSS (još jedan slučaj Pareta). Postoje korisne informacije o *opensource* : [starting-a-project](https://opensource.guide/starting-a-project/){:target="_blank"} and [getting-paid](https://opensource.guide/getting-paid/){:target="_blank"}. Što se tiče kompanija, one takođe mogu da se postaraju da [alati otvorenog koda budu sigurni](https://www.forbes.com/councils/forbestechcouncil/2022/05/10/12-ways-companies-can-ensure-open-source-tools-are-safe-and-sustainable/){:target="_blank"}.

Poređenje tipova licenci:

| Naziv            | Tip       | Kod <br />javni | Distribucija & <br />Modifikacija | Cijena  | Primjer      |
| ---------------- | --------- | ---------- | --------------  | -------------------------- | ---------------- |
| fFOSS            | Regularna | Da         | Da              | fully Free and permissive  | MIT, Apache, BSD |
| **cFOSS**        | Dualna    | Da         | Da              | cond. Free up to threshold | cF-1M            |
| sFOSS            | Dualna    | Da         | Da              | semi Free, paid commerical | GPL(s)           |
| OpenCore         | Specijalna| Da         | Da              | paid for premium features  | -                |
| Source Available | Regularna | Da         | No              | paid or freemium           | BSL              |
| Closed Source    | Regularna | No         | No              | paid or freeware           | proprietary      |

Još info:
1. [medium/the-sustainability-of-open-source](https://goldglovecb.medium.com/the-sustainability-of-open-source-7ec0390f58e8){:target="_blank"}
2. [medium/open-source-is-struggling](https://medium.com/@jankammerath/open-source-is-struggling-and-its-not-big-tech-that-is-to-blame-cfba964219f8){:target="_blank"}
3. [medium//how-we-maintain-a-healthy-open-source](https://medium.com/spiffworkflow/how-we-maintain-a-healthy-open-source-project-2e6d7115f668){:target="_blank"}
4. [medium//the-silent-uprise-of-paid-open-source](https://prasannamestha.medium.com/the-silent-uprise-of-paid-open-source-309b8d9ffc41){:target="_blank"}  
5. [dev.to/the-hidden-cost-of-free-open-source](https://dev.to/opensauced/the-hidden-cost-of-free-why-open-source-sustainability-matters-1jk7){:target="_blank"}  
6. [hendrik-erz.de/open-source-has-a-sustainability-crisis](https://hendrik-erz.de/post/open-source-has-a-sustainability-crisis){:target="_blank"}  
7. [unlockopen.com/towards-a-sustainable-solution](https://speaking.unlockopen.com/5JrQdv/towards-a-sustainable-solution-to-open-source-sustainability){:target="_blank"}
8. [dual licensing a model that works](https://www.linkedin.com/pulse/why-open-core-gpl-dual-licensing-model-works-mark-curphey/){:target="_blank"}
9. [os guide for policy](https://genevadialogue.ch/how-open-source-coordinates-a-guide-for-policy-makers/){:target="_blank"}

Ostavite poruku: [IP forma komentara](https://docs.google.com/forms/d/e/1FAIpQLSfX6OicCuvvcd8ewY0_qqKlOzegljSMmSVX_KfGwtP89EF3AQ/viewform?usp=pp_url&entry.853974697=5.+Solution+to+OpenSource+sustainability+(SOSs)+-+cFOSS){:target="_blank"} (lista [komentara](https://docs.google.com/spreadsheets/d/e/2PACX-1vQYCQRmyTGP2q3GphttZcEae9GlXohAqYy77GIdvVsh5deOfzo-M8J_S_gworsgvkH2klOfLmBoHzQO/pubhtml?gid=1455445651&single=true){:target="_blank"})  
Lista svih referenciranih [**Linkova**](https://docs.google.com/spreadsheets/d/e/2PACX-1vS2z9KBq6jiePC8rfPdAcd_b0jtfE_8gPAXPvbKV45fRenyA0fKSSTWmbMA1pd3f4yYiFTr6Wq8Dq5z/pubhtml?gid=2013428247&single=true){:target="_blank"}  

Infopedia blog Forma prijava na novosti - [Newsletter](https://docs.google.com/forms/d/e/1FAIpQLSfgtWNZVkNP9pATa0RNWj7eNoMz6XVo5D2T2m14hLLE8J78lg/viewform?usp=dialog){:target="_blank"}  
Podržano od [***codis.tech***](https://codis.tech/){:target="_blank"}

<center>QR Link do stranice</center>
![QR Link](https://quickchart.io/qr?text=https://infopedia.io/sr-latn/solution-to-opensource-sustainability/)
