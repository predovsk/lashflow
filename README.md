# LashFlow — Como gerar o `.apk` para Android

Este pacote contém o aplicativo **LashFlow** (Studio Ana Manoel) já estruturado com **Capacitor** e um workflow automático do **GitHub Actions** para gerar o `.apk` sem precisar instalar o Android Studio no seu computador.

## Opção 1: Gerar o `.apk` grátis na nuvem (GitHub Actions)
1. Crie uma conta gratuita no [GitHub](https://github.com) e crie um novo repositório (pode ser privado).
2. Descompacte este `.zip` e envie todos os arquivos (incluindo a pasta `.github`) para o repositório.
3. No GitHub, abra a aba **Actions** → clique em **Build LashFlow APK** → **Run workflow**.
4. Ao finalizar (cerca de 2–3 minutos), baixe o arquivo **LashFlow-Android-APK** (`app-debug.apk`), envie para o seu celular Android e toque para instalar (permitindo instalação de fontes desconhecidas, se solicitado).

## Opção 2: Gerar no seu computador (Android Studio)
1. Instale o Node.js (v20+) e o Android Studio.
2. Na pasta do projeto, execute:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. No Android Studio, clique em **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
