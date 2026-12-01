BIJOY GLORY — Railway 24/7 Hosting

1) ZIP extract করে GitHub-এ একটি PRIVATE repository তৈরি করে সব ফাইল upload করুন।
   accounts.json এবং token_cache.json-এ account/token data থাকতে পারে—repository PUBLIC করবেন না।
2) Railway-এ Login → New Project → Deploy from GitHub Repo → private repository select করুন।
3) Railway service → Variables-এ যোগ করুন:
   ADMIN_PASSWORD = আপনার নিজের শক্তিশালী admin password
   DATA_DIR = /data
4) Railway service → Volumes → Add Volume → Mount Path: /data
5) Deploy/ Redeploy করুন। Start command: python app.py
6) Deploy logs-এ server started/online message দেখুন। Railway-এর generated domain দিয়ে website খুলুন।

গুরুত্বপূর্ণ:
- ফোন বন্ধ থাকলেও Railway cloud server চলবে।
- Free/trial plan-এ usage limit/credit শেষ হলে service বন্ধ হতে পারে। 24/7 uptime-এর জন্য
  active paid plan/পর্যাপ্ত usage credit লাগতে পারে; কোনো cloud host-ই absolute 100% uptime guarantee করে না।
- /data volume না দিলে JSON data restart/redeploy-এ হারাতে পারে।
- ADMIN_PASSWORD অবশ্যই Variables-এ সেট করুন; default password রেখে দেবেন না।
- ZIP-এর credentials/token-গুলো গোপন রাখুন এবং public repository-তে দেবেন না।
