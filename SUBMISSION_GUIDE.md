# সাবমিশন গাইডলাইন - Module 13 Assignment

## 📋 সাবমিশনের জন্য প্রস্তুতি

### প্রথম অংশ: Jenkins CI/CD Pipeline

#### 1. Jenkins ইনস্টলেশন
- Jenkins লোকালি বা VM-এ ইনস্টল করুন
- Jenkins ডাউনলোড: https://www.jenkins.io/download/
- ইনস্টলেশনের পর http://localhost:8080-এ অ্যাক্সেস করুন
- প্রাথমিক সেটআপ সম্পন্ন করুন

#### 2. GitHub রিপোজিটরি তৈরি
- এই কোডগুলো নিজের GitHub রিপোজিটরিতে পুশ করুন
- Jenkinsfile-এ আপনার রিপোজিটরি URL আপডেট করুন

#### 3. Jenkins Pipeline কনফিগার
- Jenkins-এ নতুন Pipeline জব তৈরি করুন
- GitHub রিপোজিটরি ব্যবহার করে জব কনফিগার করুন
- Pipeline চালান

#### 4. স্ক্রিনশট নিন
- Pipeline stages এর স্ক্রিনশট
- সফল build এর স্ক্রিনশট

---

### দ্বিতীয় অংশ: Zabbix Monitoring

#### 1. Zabbix সেটআপ
- Zabbix server ইনস্টল করুন বা hosted/demo সেটআপ ব্যবহার করুন
- Zabbix ডাউনলোড: https://www.zabbix.com/download

#### 2. Host যোগ করুন
- আপনার সিস্টেমকে Zabbix-এ host হিসেবে যোগ করুন

#### 3. Monitoring কনফিগার
- CPU monitoring কনফিগার করুন
- Memory monitoring কনফিগার করুন

#### 4. Alert Trigger তৈরি
- CPU > 80% হলে alert trigger তৈরি করুন

#### 5. স্ক্রিনশট নিন
- Zabbix dashboard এর স্ক্রিনশট
- Trigger configuration এর স্ক্রিনশট

---

## 📝 রিপোর্ট লেখার গাইডলাইন (1-2 পেজ)

### 1. What you implemented (আপনি কী বাস্তবায়ন করেছেন)
- Jenkins pipeline setup বিস্তারিত
- Zabbix monitoring configuration বিস্তারিত
- প্রতিটি step এর সংক্ষিপ্ত বিবরণ

### 2. Challenges faced (মুখোমুখি হওয়া চ্যালেঞ্জ)
- Jenkins setup-এ যে সমস্যাগুলো হয়েছে
- Zabbix configuration-এ যে সমস্যাগুলো হয়েছে
- সেগুলো কীভাবে সমাধান করেছেন

### 3. Key learning (গুরুত্বপূর্ণ শিক্ষা)
- CI/CD pipeline সম্পর্কে কী শিখলেন
- System monitoring সম্পর্কে কী শিখলেন
- ভবিষ্যতে কীভাবে এই জ্ঞান ব্যবহার করবেন

---

## 📁 ফাইনাল সাবমিশন

### Docx ফাইলে সংকলন
1. রিপোর্ট লিখুন (1-2 পেজ)
2. সব স্ক্রিনশট যোগ করুন (Jenkins + Zabbix)
3. Docx ফাইলে সংরক্ষণ করুন
4. View permission দিয়ে শেয়ার করুন

---

## 📁 প্রজেক্ট ফাইলসমূহ
- `package.json` - Node.js প্রজেক্ট কনফিগারেশন
- `app.js` - সিম্পল HTTP সার্ভার
- `test.js` - বেসিক টেস্ট স্ক্রিপ্ট
- `Jenkinsfile` - Jenkins pipeline কনফিগারেশন
- `README.md` - প্রজেক্ট ডকুমেন্টেশন
