Fra CLAUDE.md til genbrugelig arkitektur — min rejse med AI-assisteret kodning

"Programming is not about typing, it's about thinking." — Rich Hickey

Det citat rammer noget, jeg har erfaret på egen krop det seneste år.

Jeg startede simpelt: et lille IPFS-projekt, hvor jeg bad Claude om at huske de beslutninger vi tog undervejs i en CLAUDE.md-fil. Det var starten på noget større, end jeg troede.

Efterhånden voksede filen. Og jeg indså, at indholdet faldt i to kategorier:

▸ Arkitekturbeslutninger — hvorfor vi valgte Axum frem for Actix, rustls frem for native-tls, SQLite til enkeltbruger-apps. Det blev til et sæt ADRs (Architecture Decision Records), som jeg nu trækker ind i hvert nyt projekt.

▸ Kodningsregler — sikkerhed (OWASP, GDPR, Argon2id), Rust/Axum-mønstre, testpraksis. De lever i en guidelines-mappe.

I dag, når jeg starter et nyt projekt, linker jeg blot disse mapper via AGENTS.md. AI-agenten kender konteksten fra dag ét.

En anden vane jeg har opbygget: ved afslutningen af hver session beder jeg AI om at skrive en kort sammenfatning — hvad vi nåede, hvilke beslutninger vi tog, hvad der venter. Næste gang jeg åbner projektet, læser jeg den op og er med det samme tilbage i konteksten. Det er som at have en kollega der altid husker, hvad vi sidst talte om.

Resultatet af det hele? Jeg bruger min energi på at tænke — på arkitektur, på tradeoffs, på hvad jeg vil bygge. Selve kodningen overlader jeg i høj grad til AI.

Det er ikke doven udvikling. Det er fokuseret udvikling.

Og det bedste af det hele? Jeg elsker at arbejde med Claude Code på mine Android-enheder via Termux. Al denne arkitektur, alle disse beslutninger — taget fra en telefon eller tablet. Udviklingsmiljøet er bogstaveligt talt i lommen.

Det kræver dog stadig opmærksomhed. AI er ikke ufejlbarlig. Jeg bad engang Claude om at sætte et testmiljø op — den valgte at bruge den samme database som produktion. Man er stadig nødt til at holde AI lidt i ørene og tænke kritisk over de valg den træffer.

Jeg er nysgerrig: hvordan arbejder I andre med AI i jeres udviklingsflow? Har I fundet måder at strukturere kontekst og beslutninger på, som virker godt? Jeg tager imod al feedback og hører meget gerne om jeres erfaringer — uanset om I er landet på noget helt andet end mig.
