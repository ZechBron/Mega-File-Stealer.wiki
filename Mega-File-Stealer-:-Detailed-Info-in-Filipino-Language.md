
<div align="center">

# Mega File Stealer [![Version](https://img.shields.io/badge/version-2.3-blue?style=flat-square)](https://github.com/ZechBron)

[![Created By: Zech Bron](https://img.shields.io/badge/Coded%20By-Zech%20Bron-red?style=for-the-badge&logo=github)](https://github.com/ZechBron)

![GitHub watchers](https://img.shields.io/github/watchers/ZechBron/Mega-File-Stealer?label=Watchers&style=flat-square)	![GitHub Repo stars](https://img.shields.io/github/stars/ZechBron/Mega-File-Stealer?label=Stars&style=flat-square)	![GitHub forks](https://img.shields.io/github/forks/ZechBron/Mega-File-Stealer?label=Forks&style=flat-square)

</div>

Sa name pa lang halata mo na kung para saan ito. Which is "nakaw files". Yung iba dyan sainyo aware na pwede mag share ng files using linux terminal, right? At yun yung ginagamit kong advantage para makanakaw ng files. Pero guyz. Noon merong limitasyon. Ftp, linux to linux only. (So di pwede sa termux. Di ko pa nasusubukan.)
And then one time napatanong ako sa sarili ko. Paano ako makakapag nakaw ng files using Termux? At ito na nga po guyz. Ito na po sa tagal ng pag hahanap ko ng paraan. Nakahanap na ako.

---

## FEATURES:
- Steal Files
- Other info written and saved as INFO.txt
   - Device Info
   - Lists of Apps
   - Directories and Files Tree
   - Location (Longitude & Latitude) *
   - Contact Lists *
   - Call Logs *
   - SMS Lists **


## INSTALLATION: 
> pkg install git -y

> git clone https://github.com/ZechBron/Mega-File-Stealer

> cd Mega-File-Stealer

> bash setup.sh

### To Update:
> bash update.sh

## To Run:
> python mega-file-stealer.py

---

## HOW TO USE:

Step 1. Gumawa po kayo ng Mega.nz account dito -> mega.nz/register

Step 2. I-run nyo po ang program ko. Tapos ilagay nyo po dyan yung username, email at password ng mega.nz account nyo. (Wag kayo mag alala hindi ko nanakawin yang mega.nz account mo. God. Just trust me.)

Step 3. Maglagay po kayo ng kahit anong fake tool name. 
(Example: MyHackingTool).
Kung ano po yung fake tool name na nilagay nyo dun, merong file na lalabas dyan with extension of " .sh".
Tulad ng example natin kanina. Kung ang nilagay nyo po dyan ay 'MyHackingTool' merong 'MyHackingTool.sh' na lalabas dyan.

Step 4. Ibigay mo sa biktima mo ang file na yun at ipa tun mo sa termux nya gamit ang command na ito:

> bash fake-tool-name.sh

Or Tulad ng example natin kanina: > bash MyHackingTool.sh

Step 5. Dapat ma kombinsi mo ang biktima mo na [mag install ng termux api na app (yung mga may askterisk kung gusto mo makuha)] i-run yung binigay mo ng napaka tagal.  Dapat makumbinsi mo ang victim mo na wag nya i-cancel yun.
Kapag nagawa mo yan. Buksan mo ang mega.nz account mo at makikita mo dun ang mga files na nakuha mo at INFO.txt na file. 
[Note: sa loob ng INFO.txt nakalagay dun yung; device info, lists of apps, directories and files tree(kung sakali hindi mo makuha lahat ng files atleast makikita mo - this is a back up), location*, contact lists*,  call logs*, sms lists**]

---

## DISADVANTAGES and LIMITATIONS:

- For INFO.txt
   - Yung mga may askerisk. Makukuha mo lang po kapag nagawa mong makombinsi ang victim mo na mag install muna ng termux api na app dito: https://m.apkpure.com/termux-api/com.termux.api/download/31-APK
   - Yung mga double askterisk naman po ay depende sa phone ng victim. (Read!! Hindi na ipinapahintulot ng google play store ang pag send ng sms at pagbasa ng sms.)
- Limitation during pag nakaw ng files
  - Ang mga useless na files (tulad ng mga: .log .caches .crash and other hidden files) ay mapapasama. Sadly. Hindi ko po alam kung paano maaayos ito. Pero expected na talaga na pati mga walang kwentang files mapapasama.
  - Ang pag download ng file na may size na 8gb ay umaabot ng 1 hour mahigit. Ganun din po sa pag nakaw ng files. Kung nagkataon na madami ang files ng victim mo, matatagalan po yan mailipat sa account mo. Hint: kapag pinaparun mo sakanya ang binigay mo, kausapin mo sya at libang libangin para ma distract sya. Basta ang goal dyan ay dapat hindi ma cancel ng victim mo yun or else di mo mananakaw lahat. Dahil sa tagal. Depende po sa internet speed.
  - Depende sa victim. (May possibility po na maubusan ng pang internet victim mo, i-cancel ng victim mo, nag shutdown phone ng victim mo, etc...) May mga pagkakataon po na hindi mo mananakaw lahat ng files nya. At dito na po papasok ang Backup Plan (tree) na nakalagay sa INFO.txt. Pwede nyo po makita ang mga directories and files nya pero di nyo po malikita ang laman ng files. 
  - Kung ang biktima mo ay matalino, pwede nya po makita o malaman ang mga ninakaw mong files. Sadly nilagyan kona ng "--disable -previous"pero ganun padin. Pero gagawa ako ng paraan kaya wag kayo mag alala.
 
---
 
## PLEASE READ THIS!

1st. Sa oras na gamitin mo ang tool na ito hindi ako responsable sa kalokohang gagawin mo. Hindi ko po sinasabi na wag nyo gamitin sa kalokohan ang tool ko. Nasasainyo po yun. Basta wala po akong kinalaman dun. Ang kutsilyo ay ginawa para gamitin sa kusina pero depende sa bumili kung gagamitin niya yun sa pag patay tao. Ang may kasalanan ay yung bumili at hindi yung gumawa. Same logic din po yun sa gawa ko.

2nd. Hindi ako kasing talino at galing tulad ng ibang programmer dyan. Hindi ko po kaya gumawa ng sariling app na nag gegenerate ng isa pang app sa pag nakaw ng files. Kung iisipin ninyo. Basic lang po itong gawa ko at hindi gaano kalakasan. At dahil dito. May possibility po na meron kayong ma encounter na errors, bugs o kung ano pa mang problema.
Sa mga users dyan. Kung sakali may ma naranasan kayong kahit anong problema. Pm nyo lang po ako O i-comment nyo po dito.
Sa mga kapwa programmers ko naman dyan. You are free to check, find erros, debug pff my work. Then pm me kung sakali meron po kayong suggestions o kahit ano pa man about it. 
You know I am always open for judgements and criticism. I appreciate every comments and opinions. Even negative one. So yeah. Pm or comment lang po. 

3rd. Paano malalaman kung gagana o gumagana ba ito?
Subukan nyo po sa sarili nyo.
Gawa ka po mega.nz acc, download termux api app, install nyo tool ko. Tapos i-run nyo po mismo sa sarili nyo yung fake tool na mage generate. And wait. At dun nyo po malalaman kung gagana ba ito.

4th. This is version 2.3. I will update this tool everytime na merong idea na pumasok sa isip ko. Hmm. Maybe sasadyain ko na gawing gray color yung itsura habang nagnanaw ng files para po di masyado mapansin ng victim. You can also help me improve it if you want.

<footer>P.S. Plano ko sana gumawa ng video tutorial at ipakita kung ano mangyayare once ni run ng victim mo ang scripr na binigay mo. Kaso kelangan ko ng taong magaling mag edit ng video lalo na't sensitive mga makikita nyo</footer>