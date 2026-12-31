# Mutma'innah content

Hadith of the Day for the Mutma'innah app, from **الرَّوضُ البَاسِم مِن خُلُقِ النَّبِی الخَاتِم ﷺ**
by Shaykh-ul-Islam Dr. Muhammad Tahir-ul-Qadri (Minhaj-ul-Quran Publications).

The app reads `https://hanihashmi786.github.io/mutmainnah-content/rawd/latest.json`.
This repo is public on purpose: GitHub Pages hosts it for free.

## Roz ki hadith daalna

1. github.com par is repo mein `rawd` folder kholein (phone ke browser se bhi ho jata hai).
2. **Add file → Create new file**.
3. File ka naam us din ki taareekh: `2026-10-05.txt`
4. Hadith waisi hi paste karein jaisi kitaab mein hai:

   ```
   Title: His generosity     (English naam, agar dena ho)
   فَصْلٌ فِي ...            (fasl, agar ho)
   حضور ﷺ کا ...            (us ka Urdu)
   (9) أَجْرُ مَنْ ...        (topic, agar ho)
   ضرورت مندوں کی ...        (us ka Urdu)
   17. عَنْ أَبِي هُرَيْرَةَ ...   (hadith, number ke saath: zaroori)
   أخرجه الطبراني ...        (takhrij)
   حضرت ابو ہریرہ ...         (Urdu tarjuma: zaroori)
   ```

5. **Commit changes**. Taqreeban 2 minute mein publish, aur 10 minute ke andar sab phones par.

**November 2026 se app "roz ki hadith" nahi rahi, kitab ban gayi hai:** fasl-wise fihrist, aur
har fasl ka reader. Ab file ki taareekh sirf tarteeb ke liye hai: ek fasl ke andar din
taareekh ki tarteeb se dikhte hain, aur aage ki taareekh wali file bhi foran dikh jati hai.
Is liye nayi file hamesha pichhli se agli taareekh par, kitab ki tarteeb mein daalein. Koi
chhoota hua hissa beech mein daalna ho toh us ki jagah ki khaali taareekh lein. (App ka purana
version abhi bhi aage ki taareekh wali file us din tak chhupata hai.)

**Allah ke aeraab** khud lag jate hain (اللّٰه). Fasl aur topic na hon toh woh lines chhor dein.

**WhatsApp wali post seedhi paste ho sakti hai.** Hadith ki line `>` se shuru ho toh number zaroori
nahi. `(1) أخرجه ...` wala footnote number, `الْحَدِيث` ka label, links, `[9/1, 16:16] ...` wali line
aur neeche kitab ka naam khud nikal jate hain. `الْقُرْآن` aur `الْآثَارُ وَالْأَقْوَالُ` heading ki tarah
dikhte hain. Jis din sirf fasl aur us ki Urdu tehreer ho (koi hadith nahi), woh bhi chalta hai.
Phone number aur group link public repo mein na daalein.

**Title** sirf pichhle dinon ki list ke liye hai (app English mein ho tab). Na dein toh list
mein topic ka Urdu dikhta hai.

**Chapters** app fasl ki heading se banati hai: jis din ki heading jo fasl kahe, woh din usi
chapter mein jata hai. Is liye har file mein fasl ki heading wahi rakhein jo kitab mein us hadith
ke upar hai; aeraab ka farq chal jata hai, alfaaz ka nahi. Heading na ho toh din pichhle din wale
chapter mein rehta hai.

## App update page

`app-version.json` (is repo ki root par) app ko batati hai ke Play par kaunsa versionCode naya hai:

```
{ "android": { "latestCode": 20, "minCode": 0 } }
```

- **latestCode**: Play par sab se naya versionCode. Is se purane app par update ka page aata hai, "Not now" ke saath.
- **minCode**: is se purana app chal hi nahi sakta, page band nahi hota. Aam taur par `0` rakhein.

Sirf versionCode likhein (`src/config/appInfo.js` ka `APP_VERSION_CODE`), version ka naam nahi. Nayi release
Play par live ho jaye tab latestCode barhayein, pehle nahi. App ise
`https://hanihashmi786.github.io/mutmainnah-content/app-version.json` se parhti hai; file ghalat ho toh build ruk
jata hai, aur app khud bhi kuch nahi dikhati.

## Agar ghalti ho

File parhi na ja sake (number wali line na mile, Urdu na mile, taareekh ghalat ho) toh
kuch bhi publish nahi hota aur GitHub email bhejta hai. **Actions** tab mein ghalti wali
file ka naam aur wajah likhi hogi. File theek kar ke dobara commit karein.

## Developer

```
node --test tools/build.test.js   # parser tests
node tools/build.js --check       # read every day file, write nothing
node tools/build.js               # build _site/rawd/latest.json + one file per month
```
