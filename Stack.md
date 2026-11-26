# Stack do Diário Dela

| Camada | Implementação |
| --- | --- |
| Interface | React e TypeScript em `src/`, com Vite, Tailwind CSS, componentes Radix e ícones Lucide. |
| Avatar de Giovanna | O Dashboard e o Calendário reutilizam `CycleAvatar`, que consome `calculations.currentPhase` e mostra quadros WebP originais, preparados localmente em `public/avatar/`. Animações CSS leves dão respiração, movimento de fase e resposta ao toque; os cinco quadros são incluídos no cache offline. |
| PWA | Service worker e Workbox armazenam recursos para uso offline após a primeira abertura online. |
| Dados | Dexie sobre IndexedDB mantém os registros no dispositivo. O backup local usa PBKDF2 e AES-GCM. |
| Android | O projeto Gradle Kotlin DSL em `android/` gera o APK. A WebView abre https://dd.jeielmiranda.com.br e o AndroidX WebKit conecta a origem autorizada ao código Kotlin. |
| Integração com o sistema | O APK intermedeia notificações e lembretes. O seletor de documentos do Android permite que Giovanna escolha arquivos de backup. |
| Compatibilidade | A migração dos registros antigos lê a base Room local. Chrome e WebView têm armazenamentos distintos. Para transferir registros entre eles, exporte o backup criptografado e importe-o no destino. |
| Qualidade | Prettier verifica formato, ESLint verifica o código web e TypeScript confere tipos. O Gradle executa os testes Android. A configuração reproduzível fica em `.github/workflows/`. |

Os testes Android usam JUnit e Robolectric. No site, o executor de testes do Node verifica a ponte com o APK e a importação de um backup Android criptografado em um IndexedDB de teste.

## Build e atualização

Use o gerenciador pnpm para instalar as dependências do site com o lockfile e execute `pnpm build`. Para compilar o APK, use JDK 17, Android Gradle Plugin 9.5.3, Kotlin Gradle Plugin 2.4.20, Gradle 9.9.2 e Android SDK 37.0 (API mínima 26, API alvo 37), e rode `./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleDebug` a partir de `android/`.

Para atualizar uma instalação que já contém o diário, o Android exige o mesmo identificador de aplicativo e um certificado de assinatura compatível. Guarde um backup criptografado antes de trocar de instalação.

[Configuração do projeto](https://github.com/Miranda3000-CPU/DD) · [Execuções e artefatos](https://github.com/Miranda3000-CPU/DD/actions)

O workflow restaura a chave dedicada do DD pelo segredo `ANDROID_DEBUG_KEYSTORE_BASE64`. Preserve uma cópia protegida dessa chave para futuras atualizações do APK de Giovanna. Uma instalação assinada por uma chave temporária do projeto anterior exige transferência por backup para a nova instalação.

## Avatar animado por quadros

Os quadros de fase e a pose de interação foram gerados a partir da referência visual da personagem e armazenados em `scripts/assets/`. `python3 scripts/process-avatar-frames.py` remove o fundo de chroma e otimiza os resultados como WebP em `public/avatar/`. O mesmo conjunto de quadros é usado no Dashboard e no Calendário. Nenhum recurso externo é necessário para exibir ou animar o avatar depois que o service worker fizer o cache. O modelo GLB continua disponível em `src/assets/avatar/giovanna.glb` como recurso de origem, mas não é usado pelo avatar das telas.

[Baixar o GLB](https://raw.githubusercontent.com/Miranda3000-CPU/DD/main/src/assets/avatar/giovanna.glb) · [Ver o Dashboard em tela de celular](https://raw.githubusercontent.com/wiki/Miranda3000-CPU/DD/screenshots/avatar-dashboard.png)
