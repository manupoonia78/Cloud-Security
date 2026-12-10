<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#Cloud-Security"><img src=".github/assets/banner.svg" width="100%" alt="Cloud Security: Encrypted cloud storage with keyword search and access control."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Run it"></a>
  <a href="#-how-it-works"><img src=".github/assets/btn-how.svg" height="48" alt="Roles"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/Cloud-Security?style=flat-square&color=60A5FA&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/Cloud-Security?style=flat-square&color=60A5FA&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/Cloud-Security?style=flat-square&color=60A5FA&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/Cloud-Security?style=flat-square&color=60A5FA&labelColor=0B1118" alt="License">

</div>

<h3 align="center">Cloud storage where every file is AES-encrypted by the admin, found by keyword, and released only on approval.</h3>

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#60A5FA','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#34D399','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#60A5FA','edgeLabelBackground':'#0B1118'}}}%%
sequenceDiagram
  participant O as Data Owner
  participant A as Cloud Admin
  participant S as Encrypted storage
  participant U as Data User
  O->>A: upload document + keywords
  A->>S: encrypt with AES, store
  U->>A: search by keyword
  A-->>U: matching files (still encrypted)
  U->>A: request access
  A->>A: approve or deny
  A-->>U: decrypted file (if approved)
```

| Role | Can |
|---|---|
| **Data Owner** | Sign up and get a unique identity code; log in; upload documents tagged with keywords |
| **Data User** | Sign up and log in; search by keyword; request access to a file |
| **Cloud Admin** | Encrypt every upload with AES; store it; review and approve or deny access requests |

## 🚀 Quick start

A Java Swing desktop app backed by MySQL (JDBC).

1. Open the project in NetBeans or IntelliJ and add the MySQL JDBC driver.
2. Create the MySQL database the app expects and update the connection strings in `src/Idbased`.
3. Run **`index.java`** for the Data Owner / Data User interface.
4. Run **`cloud_login.java`** for the Cloud Admin interface.

The `Cloudme/` folder holds sample documents and the server-side store used in the demo.

**Stack:** Java · Swing · AES (`javax.crypto`) · MySQL. **License:** [Apache 2.0](LICENSE).

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>
