---
title: "Termux cmd"
created_at: 23-07-2026 12:40 PM
updated_at: 23-07-2026 01:19 PM
tags: 
---

# Termux cmd

**১. Storage permission:**

```bash
termux-setup-storage
```

popup আসবে → Allow

এটা mirror-এর সমস্যা — Termux যে server থেকে নামাচ্ছে সেটা বাংলাদেশ থেকে দূরে।

**২. Mirror fix:**

```bash
termux-change-repo
```

Arrow key দিয়ে যেকোনো একটা mirror select করো → Enter

  
**৩. Update:**

```bash
pkg update && pkg upgrade -y
```

কোনো `(Y/I/N/O/D/Z)` আসলে `N` দাও

**৪. Core tools:**

```bash
pkg install -y python git curl wget nmap whois openssh
```

**৫. Fun/Visual tools:**

```bash
pkg install -y cmatrix figlet toilet neofetch tree htop tty-clock cbonsai
```

**৬. Ruby (lolcat-এর জন্য):**

```bash
pkg install -y ruby
```

**৭. lolcat:**

```bash
gem install lolcat
```

**৮. Security tools:**

```bash
pkg install -y hydra nikto sqlmap
```

---

Partial download cache জমে। এটা clean করার কমান্ডঃ

```bash
pkg clean
```

---

** Explain Core Tools: **

✅ Core tools দিয়ে যা যা করা যায়ঃ

**python** — script লেখা, tool বানানো, automation। Cybersecurity-র সব কিছুর ভিত্তি।

**git** — GitHub থেকে যেকোনো hacking tool এক command-এ নামানো।

```bash
git clone https://github.com/tool-name
```

**curl** — website-এর header দেখা, API call, HTTP request পাঠানো।

```bash
curl -I https://example.com
```

**wget** — সরাসরি file download।

```bash
wget https://example.com/file.zip
```

**nmap** — network scan, port scan, OS detection, vulnerability scan।

```bash
nmap -sV 192.168.1.1
```

**whois** — domain-এর মালিক, registration date, server info।

```bash
whois google.com
```

**openssh** — অন্য PC বা server-এ remotely login করা।

```bash
ssh user@192.168.1.100
```

---

এবার পরের command দাও:

```bash
pkg install -y cmatrix figlet toilet neofetch tree htop tty-clock cbonsai
```



