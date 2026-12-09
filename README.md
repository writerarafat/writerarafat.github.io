# আরাফাত হোসেন | লেখক ওয়েবসাইট

লাইভ ওয়েবসাইট: https://writerarafat.github.io/

এটি GitHub Pages-এ প্রকাশিত একটি static website। সাইটের মূল পেজ `index.html`; লেখার তথ্য, প্রদর্শন, সার্চ, ফিল্টার ও পাঠ-অভিজ্ঞতার প্রধান অংশ এই ফাইলেই পরিচালিত হয়।

## রিপোজিটরির সাজানো কাঠামো

```text
/
├── index.html                 # লাইভ হোমপেজ; পরিবর্তনের আগে পরীক্ষা আবশ্যক
├── about.html                 # পুরোনো/সহায়ক পরিচিতি পেজ
├── archive.html               # পুরোনো/সহায়ক আর্কাইভ পেজ
├── post.html                  # পুরোনো/সহায়ক লেখা পেজ
├── 404.html                   # GitHub Pages error page
├── style.css                  # পুরোনো/সহায়ক পেজগুলোর stylesheet
├── favicon.svg                # সাইট আইকন
├── robots.txt                 # সার্চ-ইঞ্জিন নির্দেশনা
├── sitemap.xml                # সার্চ-ইঞ্জিন sitemap
├── googled6ed2f73f03e0287.html # Google site verification; root-এ রাখতে হবে
├── arafat-hossain.jpg         # পুরোনো/মূল ছবি; যাচাই ছাড়া সরানো যাবে না
├── assets/                    # ওয়েবসাইটের ছবি ও visual assets
├── previews/                  # নকশার ডেমো; লাইভ হোমপেজ নয়
├── archive/                   # ZIP ও পুরোনো প্যাকেজ
└── REPO_GUIDE.md              # ভবিষ্যৎ রক্ষণাবেক্ষণের নির্দেশিকা
```

## ডেমো ও আর্কাইভ

- নকশার ডেমো: [Design demo](https://writerarafat.github.io/previews/design-demo.html)
- সাহিত্যকেন্দ্রের প্রোটোটাইপ: [Literary centre demo](https://writerarafat.github.io/previews/literary-center-demo.html)
- পুরোনো ZIP প্যাকেজ: `archive/arafat-hossain-portfolio-github-ready.zip`

ডেমো ফাইলগুলো লাইভ হোমপেজের বিকল্প নয়। পুরোনো ডেমো URL-গুলোও নতুন ঠিকানায় পাঠানো হয়।

## ভবিষ্যতে কাজ করার নিয়ম

1. প্রথমে `REPO_GUIDE.md` পড়তে হবে।
2. কাজের আগে `main` branch-এর সর্বশেষ ফাইল ও commit পরীক্ষা করতে হবে।
3. এক কাজের জন্য যত কম ফাইল সম্ভব বদলাতে হবে।
4. ছবি, লেখা, যোগাযোগের লিংক, SEO verification এবং পুরোনো পেজের নির্ভরতা যাচাই ছাড়া সরানো/মুছা যাবে না।
5. প্রতিটি পরিবর্তন আলাদা অর্থবহ commit-এ রাখতে হবে।
6. পরিবর্তনের পরে ফাইলের integrity, internal asset path এবং GitHub Pages deployment যাচাই করতে হবে।

## প্রকাশ

GitHub Pages বর্তমানে repository root থেকে প্রকাশিত। তাই `index.html`, `404.html`, verification file, `robots.txt`, `sitemap.xml` এবং `assets/`-এর পথ অকারণে সরানো যাবে না।
