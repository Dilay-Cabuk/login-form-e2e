# Login Form E2E

[English](#english) · [Türkçe](#türkçe)

## English

I built this React form during my Workintech training to practice client-side validation and end-to-end testing. The submit button stays disabled until the email and password are valid and the user accepts the terms. A valid submission displays a confirmation screen. The app has no backend and does not authenticate users.

**Stack** · React, JavaScript, Vite, Cypress

## Türkçe

Workintech eğitimim sırasında React ile geliştirdiğim bu giriş formunda e-posta adresi ve şifre tarayıcıda doğrulanır. Kullanıcı geçerli bilgiler girip kullanım koşullarını kabul ettiğinde formu gönderebilir ve onay ekranını görebilir.

Proje, form doğrulama ve uçtan uca test pratiğine odaklanır. Backend bağlantısı veya gerçek kullanıcı kimlik doğrulaması içermez.

**Teknolojiler** · React, JavaScript, Vite, Cypress

## Run locally / Projeyi çalıştırma

With Node.js and npm installed, run these commands from the project directory.  
Node.js ve npm kuruluysa proje klasöründe şu komutları çalıştır.

~~~bash
npm ci
npm run dev -- --port 5173 --strictPort
~~~

[http://localhost:5173/](http://localhost:5173/)

## Cypress tests / Cypress testleri

Keep the server running and open a second terminal in the project directory.  
Geliştirme sunucusu açıkken proje klasöründe ikinci bir terminal aç.

~~~bash
npx cypress run --spec cypress/e2e/login.cy.js
~~~

[Login.jsx](src/components/Login.jsx) · [login.cy.js](cypress/e2e/login.cy.js)

| Test case | Beklenen sonuç |
| --- | --- |
| Valid input and accepted terms → confirmation | Geçerli bilgilerle koşullar kabul edilip form gönderildiğinde onay ekranı açılır. |
| Invalid email → one error, submit disabled | Geçersiz e-posta adresi için hata mesajı görünür ve form gönderilemez. |
| Invalid email and password → two errors, submit disabled | E-posta ve şifre birlikte geçersizse iki hata mesajı görünür ve form gönderilemez. |
| Unchecked terms → submit disabled | Kullanım koşulları kabul edilmezse gönderme düğmesi pasif kalır. |
