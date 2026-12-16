# Grace & Glow Beauty Salon

Single-page luxury salon website (HTML/CSS/JS, no build step).
Files: `index.html` (site), `data.json` (kaam, videos aur services ki keematein), `images/` aur `videos/` (admin se upload hui files, khud ban jate hain).

## 1. GitHub Pages par live karna
1. github.com par naya **Public** repository banayein (e.g. `grace-and-glow`).
2. Is zip ki saari files (`index.html`, `data.json`, `.nojekyll`, `README.md`) **Add file > Upload files** se upload karein, phir **Commit changes**.
3. **Settings > Pages > Source**: "Deploy from a branch", branch `main`, folder `/ (root)`, **Save**.
4. 1-2 minute baad site live: `https://<username>.github.io/<repo-name>/`

## 2. GitHub token (ek baar)
Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
Sirf apni salon repository chunein, **Contents: Read and write** permission dein. Token kisi ko share na karein.

## 3. Admin panel
- Site ke bilkul neeche (footer mein) chhota **🔒 Admin** button hai, usay dabayein. Ya link ke end mein `#admin` lagayein, ya logo "Grace & Glow" par 5 baar jaldi click karein.
- 🔒 Admin sirf login ka darwaza hai. Password ke baghair andar kuch nazar nahi aata.
- **Pehli baar:** GitHub username, repository name, token aur apna naya password (kam az kam 8 characters) daalein. Token password se encrypt ho kar sirf isi device ke browser mein save hota hai.
- **Agli baar:** sirf password se login. Is device par neeche right corner mein **Admin** button nazar aata hai, dusre logon ko kabhi nahi.
- **Kaam:** title, category, price, tasveer. **Videos:** video file (20 MB tak) ya YouTube link. **Services ki keemat** bhi yahin se badalti hai.
- Changes ke baad **Save** dabayein; site 1-2 minute mein update hoti hai.
- **Password badalna:** panel ke andar "Password badlein". **Password bhool gayi:** login screen par "Password bhool gayi?" dabayein aur token se dobara setup karein.
- Naye phone/computer par pehli baar token se hi setup hoga (password sirf us device ka hota hai).
