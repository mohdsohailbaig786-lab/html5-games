# HTML5 Games

Yeh ek personal project hai. Isme paanch chhote browser games hain. Har game ek hi HTML file mein hai (CSS aur JavaScript andar hi likhe hain). Koi library, koi install, koi login nahi.

Live link: https://mohdsohailbaig786-lab.github.io/html5-games/

## Games

| Game | Folder | Kya hai |
| --- | --- | --- |
| Snake | `games/snake/` | Khana khaate jayein aur lamba hote jayein. Deewar aur apni body se bachein. |
| Breakout | `games/breakout/` | Paddle se ball uchhal kar saare bricks todein. |
| Memory Match | `games/memory-match/` | Cards khol kar same letter wale jore dhoondein. |
| Flappy Jumper | `games/flappy-jumper/` | Bird ko pipes ke beech se udaate hue aage badhayein. |
| Mirror World | `games/mirror-world/` | Neeli aur laal duniya ka portal khel. Controls game ke andar likhe hain. |

## Kaise khelein

**Snake**
- Keyboard: Arrow keys ya WASD se direction badlein.
- Phone: board par swipe karein, ya neeche ke arrow buttons tap karein.
- Esc ya P = pause. R = naya game. Space ya Enter = start ya pause.

**Breakout**
- Keyboard: Left/Right arrow ya A/D se paddle hilayein. Space se ball chalu karein.
- Phone ya mouse: ungli ya cursor ko neeche paddle par khiskayein. Tap se ball chalu hogi.
- Esc ya P = pause. R = dobara shuru.
- Teen lives hain. Har bricks par 10 points milte hain.

**Memory Match**
- Card par click ya tap karke palatein. Do cards same letter dikhayein to jode ban jaate hain.
- Keyboard: arrow keys se card chunein, Enter ya Space se khol dein.
- Sab 8 jode dhoondhne par game jeet jaate hain. Moves bhi dikhaye jaate hain.
- Esc ya P = pause. R = naya game.

**Flappy Jumper**
- Space, Up arrow ya W dabayein to bird udti hai. Phone par screen par tap karein.
- Pipe ke beech se nikalne par ek point milta hai.
- Esc ya P = pause. R = naya game. Crash ke baad thodi der tak restart nahi hota, taake galti se game skip na ho.

**Mirror World**
- Arrow keys ya A/D se chalein, Space ya Up arrow se kood karein.
- Portal se guzarne par duniya badalti hai. Duplicate aapki chaal copy karta hai.
- Is game ke controls aur tips game ke andar likhe hain.

## Kaise chalayein

1. Is folder ki `index.html` file browser (Chrome, Edge, Firefox) mein kholein. Wahan se kisi bhi game ka card click karein.
2. Ya seedha kisi game ki file kholein, jaise `games/snake/index.html`.
3. Ya sabse behtar tareeqa: is folder mein ek local server chalayein, jaise `python3 -m http.server 8000`, aur browser mein `http://localhost:8000` kholein.
4. Online dekhne ke liye upar wala live link kholein.

Internet ki zaroorat nahi hai. Sirf Mirror World online hone par Google Font load karta hai. Scores aur best scores sirf is browser mein save hote hain (localStorage). Kuch bhi server par nahi jata.

## Testing ka note

- Har game ki script ka syntax check hua hai, aur Snake, Breakout, Memory Match, Flappy Jumper ke main flows ek simulated DOM mein check hue hain.
- Mirror World ka apna test pehle se pass ho raha hai.
- Real browser, real phone aur chhote screen (360px) par abhi manual testing nahi hui hai. Agar koi layout ya touch issue mile to batayein.

## Note

Yeh ek personal project hai, sirf sikhne aur mazay ke liye. Production ya public use ke liye nahi bana.
