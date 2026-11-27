# DWK Welding Solutions – app Android e iPhone

Projeto Capacitor 7 com a app da DWK (catálogo, fichas de produto, pedido de orçamento, horário e contactos).

- **Nome da app:** DWK Welding Solutions
- **Identificador (Android e iOS):** `be.dwkwelding.app`
- **Versão:** 1.0 (versionCode 1)
- **Conteúdo da app:** pasta `www/` (index.html + fotos em `www/img/`)
- **Ícone e ecrã de arranque:** já gerados com o logótipo DWK, para Android e iOS

A app guarda as páginas e as fotos dentro do telemóvel, por isso abre sem internet.
Os botões de ligar, de e-mail e do mapa abrem as apps do telemóvel. Os links para dwk-welding.be abrem no navegador.

---

## 1. Preparar (uma vez, em qualquer computador)

1. Instalar o **Node.js 20 ou mais recente**: https://nodejs.org
2. Descompactar este ZIP, abrir um terminal dentro da pasta e correr:
   ```
   npm install
   npx cap sync
   ```

---

## 2. Android (Windows, Mac ou Linux)

1. Instalar o **Android Studio**: https://developer.android.com/studio
2. Na pasta do projeto, correr `npx cap open android`, ou abrir a pasta `android/` no Android Studio.
3. Esperar que o Gradle termine a sincronização. A primeira vez demora alguns minutos.
4. **Testar:** ligar um telemóvel Android por USB, com a depuração USB ativa, e carregar no ▶ Run.
   Também se pode testar num emulador.
5. **APK para instalar diretamente:** *Build → Build Bundle(s) / APK(s) → Build APK(s)*.
   O ficheiro fica em `android/app/build/outputs/apk/debug/app-debug.apk`.
6. **Ficheiro para a Play Store:** *Build → Generate Signed Bundle / APK → Android App Bundle*.
   - Criar uma *keystore* nova com o nome da DWK.
   - **Guardar a keystore e as palavras-passe num sítio seguro.** Sem elas não se consegue publicar atualizações.
   - O resultado é um ficheiro `.aab`.

### Publicar na Google Play
1. Criar a conta Google Play Console em nome da DWK: https://play.google.com/console (25 USD, pagos uma vez).
2. *Criar app* → nome "DWK Welding Solutions", idioma predefinido neerlandês (België).
3. Carregar o `.aab` em *Produção* (ou primeiro em *Teste interno*).
4. Preencher a ficha da loja:
   - ícone 512×512: `www/img/icon-512.png`;
   - capturas de ecrã: tirar no telemóvel;
   - descrição;
   - política de privacidade: pode ser a página de privacidade de dwk-welding.be.

---

## 3. iPhone / iPad (precisa de um Mac)

1. Num **Mac**, instalar o **Xcode** a partir da App Store e o **CocoaPods** (`sudo gem install cocoapods`).
2. Na pasta do projeto, correr:
   ```
   npm install
   npx cap sync ios
   npx cap open ios
   ```
3. No Xcode, selecionar o alvo **App** → *Signing & Capabilities* → escolher a *Team* da conta Apple Developer da DWK.
4. **Testar:** ligar o iPhone e carregar no ▶.
5. **Publicar:** *Product → Archive* → *Distribute App* → *App Store Connect*.

### Publicar na App Store
1. Conta **Apple Developer Program** em nome da DWK: https://developer.apple.com/programs/ (99 USD por ano).
   Para empresa é preciso o número D-U-N-S, que é gratuito.
2. Em https://appstoreconnect.apple.com criar a app com o Bundle ID `be.dwkwelding.app`.
3. Enviar a build a partir do Xcode, preencher a ficha (capturas, descrição, privacidade) e submeter para revisão.

> A Apple às vezes recusa apps que são "só um site".
> Esta app tem catálogo próprio, funciona offline e tem pedido de orçamento, o que ajuda.
> Se a Apple recusar, a solução habitual é acrescentar funções nativas, como notificações de promoções ou guardar produtos favoritos.

---

## 4. Atualizar o conteúdo

1. Editar `www/index.html` ou trocar as fotos em `www/img/`.
2. Correr `npx cap sync`.
3. Subir a versão:
   - Android: `versionCode` e `versionName` em `android/app/build.gradle`;
   - iOS: *Version / Build* no Xcode.
4. Gerar e publicar de novo, como nos passos acima.
