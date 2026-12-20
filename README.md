unzip mario-mariam-firebase.zip -d wedding
cd wedding
sed -i 's/PROJECT_ID/YOUR_ID/g' public/index.html
firebase login --no-localhost
firebase deploy --only hosting --project YOUR_ID
