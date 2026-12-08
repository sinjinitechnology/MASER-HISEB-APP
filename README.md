# মাসের হিসাব

এটি একটি static Progressive Web App (PWA)। ফোনে ইনস্টল এবং অন্যের সঙ্গে link share করতে app-টি HTTPS-এ host করতে হবে।

## প্রকাশ করা

এই folder-এর file-গুলো GitHub repo-র `main` branch-এ push করলে `.github/workflows/deploy.yml` GitHub Pages-এ app publish করবে। Repo Settings → Pages-এ **GitHub Actions** source বেছে নিন। Workflow শেষ হলে repo-র Actions page বা Pages settings-এ HTTPS URL পাবেন; সেই URL ফোনে খুললেই app ব্যবহার করা যাবে। Android Chrome-এ **ইনস্টল** বাটন, অথবা browser menu থেকে **Install app / Add to Home screen** বেছে নিন। iPhone-এ Safari-র Share menu থেকে **Add to Home Screen** চাপুন।

## অন্যকে পাঠানো

Publish করা HTTPS URL-টি পাঠান, অথবা app-এর **শেয়ার** বাটন চাপুন। যিনি link খুলবেন, তিনি নিজের ফোনে app install করতে পারবেন।

## হিসাব কোথায় থাকে

প্রতিটি ফোনের হিসাব সেই ফোনের browser-এ আলাদা করে থাকে। Link পাঠালে app পৌঁছায়; আপনার ব্যক্তিগত আয়-খরচের তথ্য অন্যের কাছে যায় না এবং ফোনগুলোর মধ্যে নিজে থেকে sync হয় না। Browser-এর site data মুছে ফেললে সেই browser-এ রাখা হিসাবও মুছে যেতে পারে।
