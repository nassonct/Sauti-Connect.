SAUTI CONNECT SYSTEM (MVP DOCUMENTATION)


1. Project Overview

Sauti Connect ni mfumo wa kidigitali unaounganisha wananchi (clients) na watoa huduma (requesters) kwa ajili ya kupata huduma za serikali kwa haraka, uwazi, na gharama zilizowekwa wazi.

Mfumo unalenga kuboresha upatikanaji wa huduma za kimtandao za serikali na kupunguza ucheleweshaji pamoja na mianya ya udanganyifu katika utoaji wa huduma.



2. Tatizo Linalotatuliwa (Problem Statement)

Katika mazingira ya sasa:

(a) Wananchi wengi hawajui taratibu sahihi za kupata huduma za serikali.
(b) Kuna ucheleweshaji mkubwa katika upatikanaji wa huduma.
(c) Wapo middlemen wanaotoza gharama zisizo rasmi (overcharging)
(d) Hakuna mfumo rahisi wa kufuatilia status ya maombi ya huduma

Taasisi kama NIDA Tanzania, BRELA Tanzania, TBS na Tanzania Revenue Authority (TRA) zinatoa huduma muhimu lakini upatikanaji wake bado unahitaji urahisishaji zaidi kwa wananchi.



3. Malengo ya Project (Objectives)

Lengo Kuu:

Kuunda mfumo rahisi unaowawezesha wananchi kuomba huduma za serikali kwa njia ya kidigitali na kufuatilia maendeleo yake kupitia waombaji (requesters) waliothibitishwa na serikali.

Malengo Mahususi:

(a) Kuwezesha usajili wa clients na requesters kwa urahisi.
(b) Kurahisisha uombaji wa huduma mbalimbali.
(c) Kuweka mfumo wa kugawa kazi kwa requesters waliopo active na waliothibitishwa 
    kwa mfumo wa offer au requester kuchagua kazi ya kuifanya anapokua free.
(d) Kutoa ufuatiliaji wa hali ya maombi (tracking system).
(e) Kuweka viwango vya bei vilivyo wazi kwa kila huduma (fixed pricing).
(f) Kuandaa msingi wa kuunganisha mfumo na taasisi za serikali (future integration).



4. Scope ya MVP (Minimum Viable Product)

Mfumo wa awali utakuwa na vipengele vifuatavyo:

-> User Roles:

(a) Client (Mwananchi).
(b) Requester (Mtoa huduma).
(c) Admin.

-> Core Features:

(a) User Registration & Login.
(b) Service Request Submission.
(c) Request Assignment (automatic kwa requester active).
(d) Request Status Tracking (Pending, In Progress, Completed).
(e) Admin Approval kwa requesters.
(f) Fixed Pricing kwa huduma.



5. Mahitaji ya Project (Requirements)

Functional Requirements:

(a) Mfumo uweze kusajili users tofauti (Clients na Requesters).
(b) Client aweze kuomba huduma.
(c) System iweze kugawa request kwa requester.
(d) Requester aweze kuona na kushughulikia kazi.
(e) Admin aweze kuthibitisha requesters.
(f) Mfumo uwe na status tracking.

Non-Functional Requirements:

(a) Mfumo uwe rahisi kutumia (user-friendly UI).
(b) Uwe na lugha mbili (Kiswahili & English).
(c) Uwe salama (authentication ya msingi).
(d) Uwe na performance nzuri kwa matumizi ya kawaida.
(e) Uwe scalable kwa maendeleo ya baadaye (Updates na Upgrades).



6. Technologies Zitakazotumika.

Frontend:

* HTML
* CSS
* JavaScript

Backend:

* Python
* Django Framework

Database:

* SQLite (kwa MVP)
* (Future: PostgreSQL)

Tools:

* Git & GitHub
* VS Code
* Figma (UI design)



7. Makadirio ya Muda (Time Estimation).

 Siku    Kazi                              
 
3 Days  Planning & UI Design              
1 Day   Setup Project (Django + Database) 
4 Days  Authentication System             
4 Days  Service Request Module            
3 Days  Request Assignment Logic          
4 Days  UI Improvements & Testing         
2 Days  Documentation & Deployment  

Jumla ni Siku 21 Hadi Mwezi 1 kwa makadirio.


8. Ulinganifu na Jamii Yetu.
   
Mfumo umezingatia mazingira ya Tanzania kwa:

(a) Kutumia lugha ya Kiswahili ili kuongeza accessibility.
(b) Kuweka huduma zinazotumika sana (TIN, NIDA, Business Registration, TBS, Birth Certificates n.k).
(c) Kurahisisha matumizi hata kwa watu wenye uelewa mdogo wa teknolojia.
(d) Kuweka gharama wazi ili kuondoa unyonyaji wa wananchi.
(e) Kuendana na mifumo ya taasisi za ndani.



9. Future Improvements

(a) Integration na APIs za taasisi kama NIDA, BRELA, TRA n.k
(b) Mobile App version (Android).
(c) Payment integration (Mobile Money - M-Pesa, Tigo Pesa, Airtel Money).
(d) Real-time chat kati ya client na requester.
(e) AI-based matching system.
(f) Notification system (SMS/Email).



10. Security Considerations.

(a) Password hashing.
(b) Role-based access control.
(c) Input validation.
(d) Basic protection dhidi ya attacks (CSRF, XSS).



11. Matazamio (Expected Impacts).

(a) Kupunguza muda wa kupata huduma.
(b) Kuongeza uwazi katika malipo.
(c) Kupunguza udanganyifu.
(d) Kuboresha experience ya wananchi kwenye huduma za serikali.



12. Hitimisho.

Sauti Connect ni hatua ya mwanzo kuelekea mabadiliko ya matumizi ya TEHAMA katika huduma za serikali kwa kuweka mifumo rahisi, wazi na inayoaminika kwa wananchi.

Mfumo huu unaweza kupanuliwa na kuwa sehemu ya mifumo rasmi ya e-government nchini Tanzania.
---Developed as a prototype aligned with Tanzania e-Government digital transformation goals.---
---
---
