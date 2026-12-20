unzip engagement-invite(1).zip -d wedding
cd wedding
sed -i 's/kerollos-youstina-engagement/YOUR_ID/g' public/index.html
firebase login --no-localhost
firebase deploy --only hosting --project YOUR_ID
https://kerollos-youstina-engagement.web.app/
