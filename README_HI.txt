MAHADEV AI TRADER — PWA पैकेज

GitHub Pages पर अपलोड करने के लिए:
1. ZIP को Extract करें।
2. इसके अंदर की सभी चीजें (index.html, manifest.json, sw.js, icons फ़ोल्डर) अपनी नई Repository के ROOT में अपलोड करें।
3. GitHub Repository > Settings > Pages में Deploy from a branch चुनें।
4. Branch: main और Folder: /(root) चुनकर Save करें।
5. Pages का HTTPS लिंक Chrome में खोलें। फिर Chrome ⋮ > Install app या Add to Home screen चुनें।

ध्यान दें: केवल index.html अपलोड न करें। manifest.json, sw.js और icons फ़ोल्डर भी जरूरी हैं।
PWA इंस्टॉल के लिए HTTPS (GitHub Pages) जरूरी है। लाइव मार्केट डेटा के लिए इंटरनेट और वैध डेटा API access आवश्यक है। Service worker ऐप की फाइलें cache करता है; लाइव डेटा/टिक के लिए इंटरनेट चाहिए।
