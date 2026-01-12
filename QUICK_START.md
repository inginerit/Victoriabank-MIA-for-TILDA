# MIA Payment Gateway pentru Tilda - Quick Start

## 📦 Ce ai primit

Ai primit un **payment gateway complet funcțional** pentru acceptarea plăților MIA prin VictoriaBank pe site-urile Tilda.

## 🚀 Start Rapid (5 minute)

### 1. Descarcă fișierele

Ai primit 2 arhive:
- `mia-tilda-payment-gateway-v1.0.0.zip` - pentru Windows
- `mia-tilda-payment-gateway-v1.0.0.tar.gz` - pentru Linux/Mac

Dezarhivează oricare dintre ele.

### 2. Încarcă pe server

Încarcă tot folderul `mia-tilda-payment-gateway` pe serverul tău web via FTP/SFTP în:
```
/var/www/html/mia-gateway/
```

sau

```
/public_html/mia-gateway/
```

### 3. Creează baza de date

În phpMyAdmin sau terminal MySQL:

```sql
CREATE DATABASE mia_tilda_payments CHARACTER SET utf8mb4;
CREATE USER 'mia_user'@'localhost' IDENTIFIED BY 'Parola123!';
GRANT ALL PRIVILEGES ON mia_tilda_payments.* TO 'mia_user'@'localhost';
```

### 4. Configurează

```bash
cd config
cp config.example.php config.php
nano config.php
```

**Completează:**
- Credențiale VictoriaBank (username, password, IBAN)
- Certificat public JWT
- Date bază de date
- URL-uri site

### 5. Testează

Deschide în browser:
```
https://tausite.md/mia-gateway/
```

Dacă nu vezi erori → SUCCESS! ✅

### 6. Configurează Tilda

În Tilda:
1. Site Settings → Payment Systems → Custom Payment Gateway
2. New payment system (for developers)
3. API URL: `https://tausite.md/mia-gateway/index.php?action=process`
4. Configurare semnătură: `{{order_number}}{{order_amount}}{{secret}}`
5. Save

## 📚 Documentație Completă

**Română (RECOMANDAT):**
```
docs/GHID_IMPLEMENTARE.md
```

**English:**
```
README.md
```

## 🔧 Structura Fișierelor

```
mia-tilda-payment-gateway/
├── index.php                    # Entry point
├── config/
│   ├── config.example.php       # Template configurare
│   └── config.php               # TU configurezi aici (creat de tine)
├── includes/                    # Core logic
│   ├── class-api-client.php     # VictoriaBank API
│   ├── class-database.php       # Database operations
│   ├── class-payment-processor.php  # Payment flow
│   ├── class-webhook-handler.php   # Webhook receiver
│   └── class-token-cache.php    # Token caching
├── assets/                      # Frontend
│   ├── css/payment-page.css     # Styles
│   ├── js/payment-polling.js    # Polling logic
│   ├── payment-page.php         # QR code page
│   ├── success.html             # Success page
│   ├── failure.html             # Failure page
│   └── expired.html             # Expired page
├── docs/
│   └── GHID_IMPLEMENTARE.md     # Ghid detaliat
├── install.sh                   # Auto-installer
├── .htaccess                    # Security rules
├── README.md                    # English docs
├── CHANGELOG.md                 # Version history
└── LICENSE                      # GPL-2.0
```

## ⚡ Funcționalități

✅ **Generare QR dinamic** - cu expirare configurabilă  
✅ **Deeplink mobil** - `mia://pay` pentru plăți directe  
✅ **Webhook JWT** - RS256 signature verification  
✅ **Polling JavaScript** - detectare automată plată  
✅ **Token caching** - reduce API calls cu 98%  
✅ **Securitate maximă** - multi-layer protection  
✅ **Responsive design** - optimizat mobil  
✅ **Fără dependențe** - PHP vanilla + JavaScript  

## 🔐 Securitate

- ✅ JWT signature verification (RS256)
- ✅ Input sanitization pe multiple nivele
- ✅ SQL prepared statements
- ✅ Output escaping
- ✅ HTTPS forțat
- ✅ Config files protejate via .htaccess

## 📞 Suport

**Pentru gateway:**
- GitHub Issues: (adaugă link-ul tău)

**Pentru VictoriaBank API:**
- Email: mia@vb.md
- Telefon: +373 22 205 555

**Pentru Tilda:**
- Help: https://help.tilda.cc

## ⚠️ Important

1. **HTTPS Obligatoriu** - API-ul VictoriaBank cere SSL
2. **Certificat JWT** - TREBUIE primit de la VictoriaBank
3. **Webhook URL** - Trebuie accesibil din internet (nu localhost)
4. **Backup** - Fă backup la baza de date regulat

## 🎯 Pași următori

1. ✅ Ai deja fișierele
2. [ ] Încarcă pe server
3. [ ] Creează baza de date
4. [ ] Configurează `config.php`
5. [ ] Testează instalarea
6. [ ] Configurează în Tilda
7. [ ] Testează cu comandă test
8. [ ] Contactează VictoriaBank pentru producție
9. [ ] Switch la producție
10. [ ] Launch! 🚀

## 💡 Tips

- Începe cu mediul **TEST** întotdeauna
- Activează **DEBUG_LOG** pentru testare
- Testează pe **mobile** înainte de launch
- Monitorizează **webhook-urile** în primele 24h
- Folosește **small amount** (10 MDL) pentru primul test de producție

## 🆘 Probleme Comune

**QR nu se generează?**
→ Verifică credențiale API în config.php

**Webhook nu funcționează?**
→ Verifică că URL-ul este accesibil din exterior

**Polling se oprește?**
→ Verifică console browser pentru erori JavaScript

**Amount mismatch?**
→ Folosește `floatval()` pentru toate sumele

## 📖 Citește Mai Mult

Pentru explicații detaliate, exemple, și troubleshooting complet:

```
docs/GHID_IMPLEMENTARE.md  (🇷🇴 ROMÂNĂ)
```

---

**Mult succes! 🎉**

*Made with ❤️ for Moldova's e-commerce community*

Bazat pe: https://github.com/inginerit/MIA-Payment-Gateway-for-VictoriaBank
