# 💎 SINET ANTIPARAZITSKI PROGRAM (v3.0)
> **Sistemski Protokol za Upravljanje Pacijentima i Terapijama**

![SINET Logo](https://via.placeholder.com/800x200/1a3a6d/ffffff?text=SINET+ULTRA+SYSTEM+v3.0)

Ovo je kompletna **Web Aplikacija** (Single Page Application architecture) dizajnirana za terapeute i ordinacije koje sprovode antiparazitske programe. Sistem radi po principu **"Local-First"**, što znači da se svi podaci čuvaju isključivo u pretraživaču korisnika (LocalStorage) radi maksimalne privatnosti i brzine.

## 🚀 Ključne Funkcionalnosti

### 1. 👥 Kartoteka Pacijenata
* Brzo dodavanje i pretraga pacijenata.
* Evidencija kontakata (Viber, WhatsApp, Email).
* Istorija lečenja.

### 2. 📋 Terapijski Terminal
* **Modularni recepti:** Tradicionalni (biljni), Farmakološki, Frekvencije, Ishrana.
* **MKB-10 podrška:** Unos dijagnoza i simptoma.
* **Print Engine:** Generisanje profesionalnih PDF izveštaja sa logom ordinacije.
* **Smart Share:** Slanje terapije direktno na WhatsApp ili Email pacijenta.

### 3. ⚙️ Podešavanja & Branding
* Unos podataka firme (Naziv, PIB, Adresa).
* Upload Loga i Pečata (čuvaju se lokalno).
* **Test Generator:** Kreiranje 10-1000 test pacijenata jednim klikom.

### 4. 🔒 Sigurnost Podataka
* **Backup:** Izvoz kompletne baze u `.json` fajl.
* **Restore:** Učitavanje baze na drugom uređaju.
* **Factory Reset:** Brisanje svih podataka (Panic button).

---

## 📂 Struktura Fajlova

| Fajl | Opis |
| :--- | :--- |
| `index.html` | **Glavni Dashboard.** Statistika, Meni i Help Modul. |
| `pacijenti.html` | **Baza Pacijenata.** CRUD operacije (Dodaj, Izmeni, Obriši). |
| `settings.html` | **Konfiguracija.** Podaci o firmi, logotipi i sistemski alati. |
| `SINETAntiparazitski_program.html` | **Terapijski Motor.** Logika za recepte i štampu. |

---

## 🛠️ Instalacija i Pokretanje

Ova aplikacija ne zahteva server, bazu podataka niti instalaciju.

### Opcija A: Lokalno (Bez interneta)
1.  Preuzmite sve fajlove.
2.  Stavite ih u jedan folder.
3.  Otvorite `index.html` u bilo kom pretraživaču (Chrome, Edge, Safari, Firefox).

### Opcija B: Hosting (Netlify / GitHub Pages)
1.  Uploadujte folder na GitHub.
2.  Povežite repozitorijum sa Netlify-jem.
3.  **Gotovo!** Aplikacija je dostupna online, a podaci su i dalje privatni (na telefonu korisnika).

---

## ⚠️ Medicinsko Odricanje Odgovornosti
Ovaj softver je alat za organizaciju podataka. Autori softvera ne snose odgovornost za terapije koje korisnik propisuje. Sadržaj terapijskih modula (doze lekova) je informativnog karaktera i zahteva stručnu verifikaciju lekara.

---
**© 2026 SINET ULTRA ARCHITECT** | *Mobile-Absolute Design*
