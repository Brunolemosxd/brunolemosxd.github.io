# OrçaOn na Play Store: passo a passo

D-U-N-S da empresa (FRETE LEMOS / MEI Bruno Lemos Webber Inacio): **820409025**.

## O que já está pronto no app
- **Venda do Pro:** no app da loja, a venda do Pro por Pix fica **escondida**. Saem os preços, o QR do Pix, a Black Friday e os botões "Virar Pro" e "Assinar Pro". Na Play Store, conteúdo digital só pode ser vendido pelo faturamento do Google Play.
  - O app da loja abre com `?origem=play` (em `android/app/src/main/res/values/strings.xml`), e o celular guarda isso em `orcaon_loja`.
  - Quem já é Pro continua Pro no app da loja, porque o plano fica na conta.
  - Quando a pessoa chega no limite grátis, aparece só "Este recurso faz parte do plano Pro" e o botão "Entendi".
  - O site e o APK antigo (`?origem=app`) continuam vendendo por Pix normalmente.
- **Android:** `targetSdk 36` e `compileSdk 36`. Versão **1.1.0**, `versionCode 5`.
- **Exclusão de conta:** dá para excluir dentro do app (Perfil > Excluir minha conta) e também pelo site.
- **Política de privacidade e termos:** publicados no site.

## 1. Criar a conta de desenvolvedor (organização)
1. Entre em https://play.google.com/console/signup com o Gmail do OrçaOn.
2. Escolha **Organização**.
3. Preencha:
   - D-U-N-S **820409025**;
   - nome e endereço **iguais** aos do cadastro na CIAL;
   - telefone e e-mail de contato.
4. Pague a taxa única de **US$ 25**.
5. Aguarde a verificação do Google, que pode levar alguns dias.

Conta de organização **não precisa** do teste fechado com 12 testadores por 14 dias. Isso só vale para conta pessoal.

## 2. Gerar o arquivo do app (AAB)
Siga o `LEIA-ME.md`. Você vai precisar da chave `orcaon-upload.jks` e da senha, que estão na sua pasta do Drive.

O arquivo gerado fica em `app/build/outputs/bundle/release/app-release.aab`.

## 3. Criar o app na Play Console
1. Toque em **Criar app**.
   - Nome: **OrçaOn - Orçamentos e Recibos** (máximo de 30 letras; no celular, embaixo do ícone, continua só "OrçaOn")
   - Idioma: Português (Brasil)
   - App ou jogo: App
   - Gratuito
2. Em **Teste e lançamento > Teste interno**, envie o `app-release.aab`. Aceite a **Assinatura de apps do Google Play**.
3. Abra **Teste e lançamento > Configuração > Integridade do app > Assinatura do app** e copie a **impressão digital SHA-256** da *chave de assinatura do app*.
   - Mande para o Claude adicionar em `/.well-known/assetlinks.json`.
   - **Sem isso, a barra de endereço aparece** no app baixado da loja.
   - Hoje ela fica em **Protegido com o Google Play > Proteção da Google Play Store > Gerencie a Assinatura de Apps do Google Play** (Chave clássica).
   - Feito em 06/12/2026: chave da Play `82:1C:D3:E9:...:B7:96` já está no `assetlinks.json`, junto com a chave antiga do APK (`35:67:15:C3:...`). As duas precisam ficar.

## 4. Conteúdo do app (Política > Conteúdo do app)
| Item | Resposta |
|---|---|
| Política de privacidade | https://brunolemosxd.github.io/politica-privacidade.html |
| Acesso ao app | Todas as funções estão disponíveis sem login: na primeira tela, toque em **"Continuar sem login"**. |
| Anúncios | Não, o app não tem anúncios. |
| Classificação do conteúdo | Categoria "Utilitário/Produtividade". Responda **Não** a tudo (violência, sexo, apostas etc.). O resultado esperado é **Livre**. |
| Público-alvo | **18 anos ou mais**. O app não é voltado para crianças. |
| Recursos financeiros | **"Meu app não oferece nenhum desses recursos financeiros"**. O app só cria orçamentos e recibos; não faz pagamentos nem empréstimos. |
| App governamental / Saúde | Não |
| Exclusão de conta | URL: https://brunolemosxd.github.io/excluir-conta.html |

### Segurança dos dados (formulário)
- **O app coleta ou compartilha dados?** Sim, coleta. **Compartilha com terceiros:** Não. O Firebase/Google é prestador de serviço, e isso não conta como compartilhamento.
- **Os dados são criptografados em trânsito?** Sim (HTTPS).
- **A pessoa pode pedir para apagar os dados?** Sim.

| Tipo de dado | Coleta? | Obrigatório? | Para quê |
|---|---|---|---|
| Informações pessoais > Nome | Sim (login Google) | Opcional (dá para usar sem login) | Funcionalidade do app, gerenciamento da conta |
| Informações pessoais > E-mail | Sim (login Google) | Opcional | Gerenciamento da conta |
| Informações pessoais > IDs do usuário | Sim (identificador da conta) | Opcional | Gerenciamento da conta, prevenção de fraude (limite grátis) |
| Fotos e vídeos > Fotos | Sim, só quando a pessoa envia uma sugestão de modelo | Opcional | Funcionalidade do app (suporte) |
| Arquivos e documentos / Outro conteúdo gerado pelo usuário | Sim, só no **backup do Pro** (perfil, clientes, orçamentos, recibos) | Opcional | Funcionalidade do app (backup) |
| IDs do dispositivo | Sim (código do aparelho para "um celular por vez") | Opcional | Segurança/prevenção de fraude |

O que **não** é coletado: localização, contatos do celular, áudio (o ditado por voz é feito pelo próprio Chrome e não é gravado), dados de pagamento e histórico de navegação.

## 5. Ficha da loja (Presença na loja > Ficha principal)
- **Nome (até 30 letras):** OrçaOn - Orçamentos e Recibos
- **Descrição curta (até 80 letras):** Faça orçamentos e recibos em PDF rápido e mande pelo WhatsApp do cliente.
- Regras do Google para o nome: sem emoji, sem "melhor", "nº 1" ou "grátis" e sem tudo em MAIÚSCULAS.
- **Descrição completa:**
  > Faça orçamentos e recibos com cara de empresa em segundos, direto do celular, e mande para o cliente pelo WhatsApp em PDF ou imagem.
  >
  > Feito para quem presta serviço: pedreiro, eletricista, pintor, encanador, vidraceiro, marmorista, calheiro, freteiro, jardineiro e muitas outras profissões.
  >
  > • Orçamentos com sua logo, seus dados e sua assinatura
  > • Vários modelos de recibo
  > • Pré-orçamento na visita: anote as medidas, veja o desenho e transforme em orçamento com um toque
  > • Vidraceiro: janela, porta e box com folhas, furos e lista de vidros para pedir
  > • Marmorista: desenhe a pedra como num caderno e o app calcula a área
  > • Lista de material calculada para cada serviço
  > • Clientes salvos, Pix com QR Code no orçamento e controle do que está a receber
  > • Ditado por voz e corretor de ortografia
  >
  > Comece grátis.
- **Ícone:** `icon-512.png` (512×512).
- **Recurso gráfico:** `capa-play-1024x500.png` (fica com você, não está no GitHub).
- **Capturas de tela:** de 2 a 8 prints do celular, por exemplo: tela inicial, orçamento pronto em PDF, recibo, pré-orçamento do vidraceiro e caderno do marmorista.
- **Categoria:** Empresas (ou Produtividade).
- **E-mail de contato:** o do OrçaOn. Site: https://orcaonapp.github.io

## 6. Publicar
Depois do teste interno, vá em **Produção > Criar versão**, use o mesmo AAB e envie para revisão. A primeira revisão costuma levar de alguns dias a 1 semana.

## Próxima etapa (depois de publicado): vender o Pro pela Play Store
Para voltar a vender o Pro **dentro** do app da loja, é preciso usar o **Google Play Billing**.

1. Criar as assinaturas (mensal e anual) na Play Console.
2. Usar a Digital Goods API no app.
3. Fazer uma Cloud Function para confirmar a compra e liberar o Pro no Firestore. Essa parte exige o plano Blaze do Firebase.

Até lá, a venda do Pro continua pelo site, por Pix.
