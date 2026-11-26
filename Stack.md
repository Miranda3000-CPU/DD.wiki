# Stack do Diário Dela

| Camada | Implementação |
| --- | --- |
| Interface | React e TypeScript em `src/`, com Vite, Tailwind CSS, componentes Radix e ícones Lucide. |
| Avatar de Giovanna | O Dashboard desenha um único modelo GLB local com Three.js e WebGL 2. A cena usa a fase estimada pelo diário para animar a personagem. O service worker inclui o modelo e o renderizador no cache offline. |
| PWA | Service worker e Workbox armazenam recursos para uso offline após a primeira abertura online. |
| Dados | Dexie sobre IndexedDB mantém os registros no dispositivo. O backup local usa PBKDF2 e AES-GCM. |
| Android | O projeto Gradle Kotlin DSL em `android/` gera o APK. A WebView abre https://dd.jeielmiranda.com.br e o AndroidX WebKit conecta a origem autorizada ao código Kotlin. |
| Integração com o sistema | O APK intermedeia notificações e lembretes. O seletor de documentos do Android permite que Giovanna escolha arquivos de backup. |
| Compatibilidade | A migração dos registros antigos lê a base Room local. Chrome e WebView têm armazenamentos distintos. Para transferir registros entre eles, exporte o backup criptografado e importe-o no destino. |
| Qualidade | Prettier verifica formato, ESLint verifica o código web e TypeScript confere tipos. O Gradle executa os testes Android. A configuração reproduzível fica em `.github/workflows/`. |

Os testes Android usam JUnit e Robolectric. No site, o executor de testes do Node verifica a ponte com o APK e a importação de um backup Android criptografado em um IndexedDB de teste.

## Build e atualização

Use o gerenciador pnpm para instalar as dependências do site com o lockfile e execute `pnpm build`. Para compilar o APK, use JDK 17 e instale a plataforma Android SDK 37.0 (API mínima 26, API alvo 37) e rode `./gradlew :app:testDebugUnitTest :app:assembleDebug` a partir de `android/`.

Para atualizar uma instalação que já contém o diário, o Android exige o mesmo identificador de aplicativo e um certificado de assinatura compatível. Guarde um backup criptografado antes de trocar de instalação.

[Configuração do projeto](https://github.com/Miranda3000-CPU/DD) · [Execuções e artefatos](https://github.com/Miranda3000-CPU/DD/actions)

O workflow restaura a chave dedicada do DD pelo segredo `ANDROID_DEBUG_KEYSTORE_BASE64`. Preserve uma cópia protegida dessa chave para futuras atualizações do APK de Giovanna. Uma instalação assinada por uma chave temporária do projeto anterior exige transferência por backup para a nova instalação.

## Personagem 3D

O arquivo reutilizável inclui o clipe de respiração `Luteal_Breath` e controles de cabeça, olhos, sorriso, braços e antebraços. A cena do Dashboard anima esses controles ao receber `calculations.currentPhase` e `calculations.cycleDay`. O modelo pode ser recriado com Python 3, Pillow e `python3 tools/build_avatar.py`.

[Baixar o GLB](https://raw.githubusercontent.com/Miranda3000-CPU/DD/main/src/assets/avatar/giovanna.glb) · [Ver o Dashboard em tela de celular](https://raw.githubusercontent.com/wiki/Miranda3000-CPU/DD/screenshots/avatar-dashboard.png)
