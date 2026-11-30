# Gerar e testar o APK

Passo a passo do APK de teste e do APK final, pelo EAS (perfil `preview`). A v1 sai **só como
APK** (decidido em 05/11): sem Play Store nem App Store.

O projeto pertence à **organização Expo `kolae`** (`owner` no `app.config.ts`; saiu da conta
pessoal `satiru` no PR #14). Quem roda o build precisa ser membro dela: sem isso, o EAS responde
"Entity not authorized". Membros são convidados em expo.dev › organização `kolae` › Members.

## O que já está pronto no projeto

- `eas.json`, perfil `preview`: gera **APK** (não AAB), distribuição interna e aponta para a
  produção (`https://kolae.online/api/v1`, mocks desligados).
- `app.config.ts`: pacote **`br.com.kolae.app`**; a chave do Maps vem da variável
  **`GOOGLE_MAPS_ANDROID_API_KEY`**, que **nunca** fica escrita no repositório.
- R8 desligado (`expo-build-properties`): com ele, o APK fechava ao abrir (removia o Room do
  WorkManager).
- A produção é `https://`, então não precisa liberar tráfego HTTP.

## 1. Chave do Google Maps para Android (uma vez só)

Sem ela, **o mapa do APK fica cinza** (no Expo Go funciona, porque usa a chave do próprio Expo
Go). A chave do site (`kolae.online`) é outra e não serve aqui.

1. No [Google Cloud Console](https://console.cloud.google.com/), no projeto do Kolae (ou num
   novo), ative a API **Maps SDK for Android**. O Google pede uma conta de faturamento ativa no
   projeto.
2. Em **APIs e serviços › Credenciais › Criar credenciais › Chave de API**.
3. Restrinja a chave:
   - **Restrições de aplicativo:** Apps Android. Adicione o pacote `br.com.kolae.app` e o
     **SHA-1** do certificado do EAS (próximo item).
   - **Restrições de API:** só **Maps SDK for Android**.
4. Para pegar o SHA-1 do EAS:
   ```
   npx eas-cli@latest credentials -p android
   ```
   Escolha o perfil `preview`, depois **Keystore**. Ele mostra o **SHA1 Fingerprint**. Também
   aparece no expo.dev, em *Projeto › Credentials › Android*. Se ainda não existir keystore,
   o primeiro build cria uma; depois é só voltar e copiar o SHA-1.

## 2. Guardar a chave no EAS (uma vez só)

```
npx eas-cli@latest env:create --name GOOGLE_MAPS_ANDROID_API_KEY --value "<a chave>" --environment preview --visibility sensitive
```

Ou pelo expo.dev: *Projeto › Environment variables*, no environment **preview**. Confira com:

```
npx eas-cli@latest env:list --environment preview
```

## 3. Gerar o APK

```
npx eas-cli@latest login
npx eas-cli@latest build -p android --profile preview
```

O build roda na nuvem do Expo (o plano gratuito tem 15 builds de Android por mês) e leva de 10
a 30 minutos na fila gratuita. No fim aparece um **link e um QR code**. Abra no celular, baixe
e instale (o Android pede para permitir "instalar apps desconhecidos" do navegador).

- Antes de cada build, rode `npx tsc --noEmit` e `npx expo lint`.
- No Windows, use o **PowerShell**, não o WSL. Se o PowerShell bloquear scripts, troque `npx`
  por `npx.cmd`. Se o login pelo navegador falhar, entre com usuário e senha no terminal.

## 4. Testar pelo 4G (Wi-Fi desligado)

Desligue o Wi-Fi para garantir que nada depende da rede de casa.

- [ ] Abre sem fechar sozinho; a splash some com fade, sem pisca.
- [ ] Cadastro (as duas etapas e a roleta de data), sair, login, "Lembrar de mim".
- [ ] Esqueci a senha: o e-mail chega.
- [ ] Pesquisar: resumo "quadras livres agora", filtros, busca, resultados, "Ver no mapa".
- [ ] **Mapa com o mapa de fundo (não cinza)**, pinos com status e a posição da pessoa.
- [ ] Detalhe da quadra, fotos, "Agendar" (agenda do dia) e **"Falar com o dono"** abrindo o
      WhatsApp.
- [ ] **Chat real:** "Conversar" numa quadra, mandar uma mensagem, responder pelo painel do site
      (Mensagens) e ver a resposta chegar sozinha no app em até 5 s; o número de não lidas em
      Menu › Mensagens. Sem o aviso "Prévia" (com ele, o `EXPO_PUBLIC_MOCK_CHAT` está `true`).
- [ ] Favoritar e ver em Favoritos; trocar a foto do perfil (da galeria).
- [ ] Configurações mostra **"Kolae 1.0.0"** no rodapé (a versão do APK).
- [ ] Configurações: tema escuro, Alto contraste, texto grande, outro idioma.
- [ ] Sem internet (modo avião): a faixa "sem conexão" aparece e o app volta sozinho.

## Se der problema

| Sintoma | Causa provável |
| :---- | :---- |
| Mapa cinza, só com os pinos | Chave ausente no environment `preview`, SHA-1 ou pacote errados na restrição, ou a API Maps SDK for Android não está ativa |
| App fecha ao abrir | Erro nativo; ver o log com `adb logcat *:E` com o celular no cabo. Se citar R8 ou Room, conferir o `expo-build-properties` |
| Login dá erro de rede | Conferir a URL no `eas.json` (`https://kolae.online/api/v1`) |
| Localização nunca aparece | Permissão negada ao Kolae (Ajustes › Apps › Kolae › Permissões) ou GPS desligado |

## Versões e APKs novos

O APK da entrega é a **v1.0.0** (tag `v1.0.0`, `versionCode` 1). Para cada APK novo:

1. **`versionCode`** no `app.config.ts`: **sempre sobe 1** (1, 2, 3...), mesmo que a versão não
   mude. É assim que o Android aceita instalar o APK novo por cima do antigo, sem perder a sessão.
2. **`version`** no `app.config.ts` e no `package.json` (sempre iguais), pelo
   [SemVer](https://semver.org/lang/pt-BR/): correção `1.0.1`, funcionalidade nova `1.1.0`.
3. Mova as notas de `changelog/` para uma seção nova do `CHANGELOG.md`, gere o APK, crie a tag
   `vX.Y.Z` e a release no GitHub com o texto dessa seção.
4. **Anexe o APK à release com o nome exato `kolae.apk`** (renomeie o arquivo que o EAS baixa;
   na release, arraste para "Attach binaries"). A página de download
   (<https://thesatiru.github.io/kolae-mobile/>) aponta para
   `releases/latest/download/kolae.apk`: com outro nome, o botão fica "APK em breve". Não edite
   a página: versão, tamanho, data e SHA-256 vêm da release sozinhos.

Assim, o rodapé de Configurações ("Kolae 1.0.1") diz qual APK cada pessoa tem instalado.

## Página de download

- Arquivos em `site/` (o `index.html` e o símbolo e o ícone em `site/img/`), publicados pelo
  workflow `.github/workflows/pages.yml` a cada mudança na `main`.
- **Uma vez só:** em Settings › Pages, escolher **GitHub Actions** como fonte (quem administra o
  repositório). Depois, Actions › "Página de download" › *Run workflow* publica a primeira vez.
  Sem isso, o workflow falha em `configure-pages` com **"Get Pages site failed... Not Found"**: o
  token do Actions não consegue ligar o Pages sozinho.
- O APK **nunca** vai para o Git (é grande e o GitHub recusa arquivos acima de 100 MB): só na
  release, como `kolae.apk`.
- Para testar a página no computador: `npx http-server site` e abrir o endereço que ele mostrar.
