# Changelog

Todas as mudanças relevantes deste projeto ficam registradas aqui.

O formato segue [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
e a versão usa CalVer `ANO.MES.REVISAO`, declarada em `package.json` e exibida no
rodapé da página. As versões anteriores a este arquivo foram reconstruídas a
partir do histórico do repositório, então descrevem o efeito de cada entrega, e
não a lista de commits.

## [Unreleased]

## [2026.12.2] - 2026-12-25

### 🔧 Changed

- **Favicon legível na aba do navegador** (`favicon.svg` e `favicon.ico`): a digital
  completa virava uma mancha em 16px. O favicon agora é a digital reduzida a 3 curvas
  grossas, com fundo transparente, o mesmo desenho do ícone do SelfDesk. Os ícones de
  app, de 180px para cima, continuam com a digital completa.

## [2026.12.1] - 2026-12-13

### ✨ Added

- `ARCHITECTURE.md` na raiz, com o mapa do sistema: o pipeline de build, o
  coletor de números da API do GitHub, os geradores de marca e de cabeçalhos, os
  dois workflows e o Worker que serve a página, com os fluxos entre eles. A
  árvore de diretórios saiu do `CLAUDE.md` e passou a viver lá.

### 🔧 Changed

- Card do **DIY na Prática** (`src/content/projects/diy.json`) marcado como repositório fechado (`closed: true`, categoria `infra`) e sem links públicos (`link` e `repo` removidos), depois que o `cateim/DIY` passou a privado e o GitHub Pages antigo foi desligado.

- A ação que publica no Cloudflare Workers subiu da v3 para a v4.1.3, fixada por
  SHA como antes. Ela roda no Node 24, e o aviso de Node 20 descontinuado sumiu
  do deploy. O Wrangler usado continua o 4 do `package.json`.

- O deploy não cobra versão nova quando o commit só mexe no `ARCHITECTURE.md`,
  como já acontecia com o `CLAUDE.md` e o `CHANGELOG.md`: é documentação, e o
  site no ar não muda.

## [2026.11.1] - 2026-11-01

### ✨ Added

- Política de privacidade em `/privacidade` e `/en/privacy`, com link no rodapé
  das quatro páginas. Ela descreve o que o site faz de fato (nenhum cookie,
  analytics, armazenamento no navegador ou formulário), o papel do Cloudflare
  como hospedagem, o destino das mensagens de contato e as ferramentas pessoais
  que entram com login do Google. A tela de consentimento OAuth do Google só
  publica um app com página inicial e política num domínio próprio, e é esse
  app que sincroniza o Google Drive do dono.

### 🔧 Changed

- O `Base.astro` aceita `pagina="privacidade"`: troca título, descrição,
  canonical e a troca de idioma para o endereço equivalente, deixa a trilha de
  fora e aponta a navegação para as seções da landing (`/#lab`, `/en#lab`).
- O sitemap passa a listar as quatro URLs, cada uma com a alternativa no outro
  idioma.

## [2026.10.1] - 2026-10-03

### ✨ Added

- Três projetos novos na vitrine, todos de código aberto: **Tasmota IR**
  (integração do Home Assistant que aprende e envia infravermelho por qualquer
  placa Tasmota), **Tasmota para KinCony** (gravador pelo navegador dos builds
  do Tasmota para as placas AG8 e KC868-A16v3) e **Custom Branding** (marca
  própria no Home Assistant, da aba à tela de login). Os dois primeiros trazem
  na nota de campo as correções que viraram PR aceito no Tasmota oficial. A
  vitrine passa de 20 para 23 projetos; Origo e ai-memory, que são projetos de
  outras pessoas, continuam no fim da lista.

### 🔧 Changed

- A descrição da página, em português e em inglês, cita o novo total de
  projetos. O `CLAUDE.md` deixou de escrever o total por extenso, pelo mesmo
  motivo que o teste de contagens existe: número escrito à mão vira mentira
  sozinho.

### 🐛 Fixed

- O contador de PRs aceitos fora de casa voltou a contar o
  [Blockstream/Jade#335](https://github.com/Blockstream/Jade/pull/335), a opção de
  girar a imagem da câmera em 180 graus. A Blockstream aplicou a mudança na
  branch interna e fechou o PR sem merge, como faz com os outros, e o commit
  `9c097297` está no `master` deles. Sem a entrada na lista de aceitos sem merge,
  a barra de prova e os badges do perfil mostravam 19 em vez de 20.

## [2026.8.12] - 2026-08-31

### 🐛 Fixed

- A Content-Security-Policy parou de recusar um script em toda visita. A zona
  roda com Bot Fight Mode, e no plano gratuito isso liga o JavaScript Detections
  da Cloudflare sem permitir desligar apenas ele. O JSD injeta um script embutido
  em toda resposta HTML **depois** que o Worker respondeu, então o hash dele não
  existe quando o `_headers` é gerado. Medido em produção nas duas rotas: onze
  blocos embutidos, um deles sem hash, e um `Refused to execute inline script` no
  console de cada visitante. As páginas do site nunca foram afetadas, porque os
  sete scripts do projeto têm hash e executam.

  Corrigir por hash é impossível: o script carrega o ray id e um timestamp, e
  muda a cada requisição. A saída que a Cloudflare recomenda é nonce, que exige
  valor novo por resposta e portanto um Worker, e aí esbarra numa circularidade:
  montar uma `Response` no Worker para inserir o nonce faz a resposta passar a
  ser gerada pelo código do Worker, e ela perde todos os cabeçalhos deste
  arquivo. O conserto destruiria o que conserta. Snippets resolveriam, mas
  exigem plano pago, e as Transform Rules não têm gerador de valor aleatório:
  derivar o nonce do ray id o torna previsível, o que é `unsafe-inline` com
  passos a mais.

  A saída foi `Cache-Control: no-transform` nas rotas HTML, que a documentação
  do JSD nomeia como a condição que impede a injeção. Cabe inteiro no `_headers`
  que já existe, sem Worker e sem mudar de plano. O campo `js_detection.passed`
  passa de `false` para `missing`, o que não altera nada, porque nenhuma regra de
  WAF usa esse campo. As rotas saem do `dist`, nunca escritas à mão, e os assets
  seguem sem `no-transform`, onde a transformação não atrapalha.

## [2026.8.11] - 2026-08-30

### ✨ Added

- Cabeçalhos de segurança em toda resposta, gerados por `scripts/build-headers.mjs`
  e servidos pelo Workers Static Assets através de `dist/_headers`. A
  Content-Security-Policy não usa `unsafe-inline`: ela carrega o hash sha256 de
  cada bloco embutido, calculado a partir do HTML recém-construído.
- `/.well-known/security.txt` no formato RFC 9116, com canal de contato para
  quem encontrar uma vulnerabilidade.
- `tests/cabecalhos.test.mjs`, que trava as invariantes da política: nenhum
  `unsafe-inline` em script, `data:` presente em `font-src`, elemento e atributo
  de estilo separados, nenhuma origem externa, e todo bloco embutido do `dist`
  com hash correspondente.
- `.github/dependabot.yml` para npm e github-actions, semanal e com minor e patch
  agrupados.

### 🔧 Changed

- `npm run build` passou a gerar os cabeçalhos como último passo, depois do
  `build-og`, porque a política depende do HTML já construído.
- A action `cloudflare/wrangler-action` passou a ser referenciada por SHA de
  commit em vez de pela tag `v3`. Ela recebe o token que publica em produção, e
  tag é referência mutável.
- O checkout do deploy não persiste mais a credencial no runner: nada naquele
  workflow escreve no repositório.
- O token da Cloudflare saiu da linha de comando do `curl` de verificação e
  passa por stdin, fora do `argv` visível a outros processos.
- O portão de versão do deploy passou a isentar `.gitignore` e `CHANGELOG.md`,
  ao lado dos arquivos que já estavam na lista. Nenhum dos dois altera um byte
  do que o visitante recebe, e exigir revisão neles fazia o rodapé anunciar uma
  mudança que o site não teve, justamente o contrário do que o passo protege.
  Levantamento das vinte e seis execuções do workflow: das nove que falharam,
  quatro foram este portão, mais do que qualquer outra causa. A isenção não
  vaza, porque continua bastando um arquivo de código no mesmo commit para a
  revisão voltar a ser exigida.

### 🔐 Security

- `scripts/fetch-stats.mjs` parou de imprimir o nome de repositórios privados.
  O repositório é público, portanto o log do Actions também é, e a execução
  semanal publicava o inventário completo: nome de cada repositório privado com
  a contagem exata de commits. Medido em uma execução real: quatorze nomes, três
  deles sem qualquer relação com o portfólio. O número da página sempre precisou
  apenas da soma. Para depurar localmente existe `SELFLABS_VERBOSE=1`, que o CI
  nunca define.
- O HSTS publicado cobre apenas o apex, sem `includeSubDomains` e sem `preload`.
  A zona carrega dezenas de subdomínios apontando para túneis do homelab e da
  VPS, e `includeSubDomains` ordenaria ao navegador exigir HTTPS válido em todos
  eles por um ano a partir da primeira visita à página.

## [2026.8.10] - 2026-08-30

### 🐛 Fixed

- O passo de build do deploy voltou a rodar. A revisão anterior levou junto, sem
  querer, uma alteração que já estava na árvore de trabalho: o script `build` do
  `package.json` passou a chamar `scripts/build-headers.mjs`, que ainda não está
  versionado. No CI o arquivo não existe, e o build morria com `MODULE_NOT_FOUND`
  depois de já ter gerado todos os bitmaps. A linha voltou ao que era, e o passo
  de headers entra junto com o próprio script, no commit dele.

## [2026.8.9] - 2026-08-30

### ✨ Added

- `email-lockup.png`, gerado por `scripts/build-og.mjs` e publicado no apex. É o
  lockup de 440 pixels que o cabeçalho dos e-mails transacionais passa a usar.
  Até aqui `ISOTIPO_URL` apontava para o `apple-touch-icon.png`, um ícone
  quadrado de 180 pixels fazendo papel de lockup, porque era o único bitmap de
  formato aproximado que o domínio publicava. O arquivo sai achatado sobre o
  petróleo e sem canal alfa: o Outlook recompõe PNG transparente sobre o próprio
  fundo, e o wordmark ciano sobre branco mede 1,45:1, ou seja, desaparece.
  Medido: 440 x 146, três canais, 6,5 KB.

### 🔧 Changed

- O `.gitignore` foi reorganizado no padrão de seções comentadas da casa, com as
  regras do Wrangler distribuídas entre build e ambiente, e nenhuma linha
  anterior descartada. O verificador acusa dezessete seções e trinta e cinco
  regras, sem nenhum arquivo já versionado afetado.

### 🔐 Security

- `propostas/` e `relatorios/` passaram a ser ignorados. Documentos gerados a
  partir do modelo Self-Labs carregam nome de cliente, endereço do local,
  valores negociados e a topologia da rede instalada, e este repositório é
  público. A regra entrou antes do primeiro documento existir, porque um arquivo
  que alcança o histórico continua nele depois de apagado.
- `selflabs-assets/` também é ignorado. O gerador de documentos copia a marca ao
  lado de cada arquivo, e esses SVGs já são versionados uma vez em
  `src/assets/brand`.

## [2026.8.8] - 2026-08-24

### 🐛 Fixed

- O ECG do topo voltou a pulsar sob `prefers-reduced-motion`, na metade da
  cadência. O Chromium zera a duração de toda animação declarada em CSS quando a
  preferência está ligada, então a animação passou a ser redirigida por
  JavaScript pela Web Animations API, que não sofre esse corte.
- A contagem de projetos deixou de existir escrita à mão em qualquer lugar: ela
  é derivada dos arquivos da vitrine.

## [2026.8.7] - 2026-08-24

### ✨ Added

- Os pull requests aceitos em projetos de outras pessoas passaram a ser contados
  mesmo quando o merge não deixou botão, via API de busca.
- O Home Assistant entrou na vitrine.

### 🔧 Changed

- Os números de prova passaram a contar repositórios privados. Só o público
  subestimava de forma silenciosa: de 501 commits em 13 repositórios para 1397
  em 28, dos quais 14 privados.

### 🐛 Fixed

- O ECG foi reconstruído como varredura, com a fita parada e o cabeçote correndo
  por cima, e a máscara passou a terminar no mesmo valor que define o percurso.
  O ponto deixou de sumir antes do fim.
- O fio da trilha lateral passou a medir as vias, e não a janela.
- Contraste, âncoras e justificação corrigidos conforme auditoria.
- O commit do robô de números voltou a disparar o deploy: sem autenticar o
  checkout com um token próprio, o Actions não dispara workflow para evento
  criado com o `GITHUB_TOKEN` padrão, e a página seguia servindo números velhos.

## [2026.8.6] - 2026-08-23

### 🔧 Changed

- Migração para o Astro 7, com o cache do Vite escrito fora da árvore do
  projeto no Windows. Todo diretório deste checkout carrega o atributo ReadOnly,
  e o `rmdir` do Node falha com EPERM nele, o que matava o servidor de
  desenvolvimento a cada reotimização.

## [2026.8.3] - 2026-08-21

### 🐛 Fixed

- Formatação aplicada ao arquivo de textos da interface.

## [2026.8.2] - 2026-08-21

### ✨ Added

- Navegação em telas estreitas por `<dialog>`, rolagem suave nativa e corpo de
  texto justificado a partir de 48rem.

### 🐛 Fixed

- O filtro da vitrine passou a esconder os cartões de fato.
- O encaixe de rolagem parou de brigar com a rolagem suave em telas de toque.
- O respeito a `prefers-reduced-motion` na rolagem ficou a cargo do navegador.

## [2026.8.1] - 2026-08-21

### ✨ Added

- Primeira publicação da página institucional: estática, bilíngue em `/` e
  `/en`, com vitrine de projetos, princípios de engenharia e quatro números
  derivados da API do GitHub. Servida pelo Cloudflare Workers Static Assets no
  apex de `selflabs.org`, sem runtime, sem banco e sem endpoint.

## Legenda

| Tipo          | Significado                               |
| ------------- | ----------------------------------------- |
| ✨ Added      | funcionalidade nova                       |
| 🔧 Changed    | mudança em funcionalidade existente       |
| ⚠️ Deprecated | funcionalidade que será removida em breve |
| 🗑️ Removed    | funcionalidade removida nesta versão      |
| 🐛 Fixed      | correção de defeito                       |
| 🔐 Security   | vulnerabilidade tratada e endurecimento   |

[Unreleased]: https://github.com/self-labs/self-labs/compare/v2026.12.2...HEAD
[2026.12.2]: https://github.com/self-labs/self-labs/compare/v2026.12.1...v2026.12.2
[2026.12.1]: https://github.com/self-labs/self-labs/compare/v2026.11.1...v2026.12.1
[2026.11.1]: https://github.com/self-labs/self-labs/compare/v2026.10.1...c450003
[2026.10.1]: https://github.com/self-labs/self-labs/compare/d95e7ed...v2026.10.1
[2026.8.12]: https://github.com/self-labs/self-labs/compare/d9d8483...d95e7ed
[2026.8.11]: https://github.com/self-labs/self-labs/compare/3f0315d...d9d8483
[2026.8.10]: https://github.com/self-labs/self-labs/compare/692b481...3f0315d
[2026.8.9]: https://github.com/self-labs/self-labs/compare/0c9bc7e...692b481
[2026.8.8]: https://github.com/self-labs/self-labs/compare/a57399e...0c9bc7e
[2026.8.7]: https://github.com/self-labs/self-labs/compare/7caccba...a57399e
[2026.8.6]: https://github.com/self-labs/self-labs/compare/68ee685...7caccba
[2026.8.3]: https://github.com/self-labs/self-labs/compare/7ceb477...68ee685
[2026.8.2]: https://github.com/self-labs/self-labs/compare/60733ee...7ceb477
[2026.8.1]: https://github.com/self-labs/self-labs/compare/42626ac...60733ee
