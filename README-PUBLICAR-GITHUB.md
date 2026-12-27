# Painel WMS B50 — Publicação no GitHub Pages

Versão do painel **Monitoramento Operacional WMS — Centro de Distribuição B50**
preparada para o GitHub Pages. Nesta versão o **botão hambúrguer (☰) e o menu
lateral foram removidos**: os colaboradores veem apenas a tela principal
(cards de produção, tabelas e alertas).

## Arquivos desta pasta

| Arquivo | Função |
| --- | --- |
| `index.html` | Tela principal do painel (já sem o botão ☰ e sem o menu lateral) |
| `dados.js` | Base de dados exportada pela macro da planilha `Producao.xlsm` |
| `dashboard-adapter.js` | Converte `dados.js` no formato usado pela tela |
| `prezunic.png` | Logotipo do cabeçalho |
| `.nojekyll` | Evita o processamento do Jekyll (deixar na raiz) |

## Como publicar (passo a passo pela página do GitHub, sem instalar nada)

1. Acesse <https://github.com/new> e faça login com a conta da empresa.
2. Em **Repository name**, digite ex: `painel-wms-b50`.
3. Deixe **Public** (necessário para o GitHub Pages gratuito) ou **Private**
   (só serve com GitHub Pro/Enterprise — ver a observação de privacidade abaixo).
4. Clique em **Create repository**.
5. Na página do repositório, clique em **Add file → Upload files**.
6. Arraste **todos os arquivos desta pasta** (mantidos na raiz, sem subpasta):
   `index.html`, `dados.js`, `dashboard-adapter.js`, `prezunic.png`, `.nojekyll`.
7. Clique em **Commit changes**.
8. Vá em **Settings → Pages** (menu lateral).
9. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
10. Em **Branch**, escolha `main`, pasta `/ (root)`, e clique em **Save**.
11. Aguarde 1–2 minutos. O link aparecerá no topo da aba **Pages**, no formato:

    `https://SEU-USUARIO-OU-ORG.github.io/painel-wms-b50/`

    Esse é o link único que pode ser fixado nos computadores da operação.

## Como atualizar os dados (todo dia/turno)

1. Abra a planilha `Producao.xlsm` no computador onde a macro roda.
2. Execute a macro de exportação para gerar o novo `dados.js`.
3. No GitHub, **Add file → Upload files** (ou clique no arquivo `dados.js →
   lápis Edit) e substitua o `dados.js` antigo pelo novo.
4. **Commit changes**. A tela é atualizada em instantes (não muda o link).

> Dica: a data e o turno da tela também podem ser trocados pela URL:
> `.../painel-wms-b50/?data=2026-12-24&turno=NOITE`
> (valores aceitos em `turno`: MANHÃ, TARDE, NOITE; sem parâmetro = TODOS).

## O que foi removido/desativado nesta versão

- Botão **☰** do cabeçalho e toda a barra lateral (Análises, Crossdocking,
  Extrações, Reabastecimento, Evolução por Hora, Histórico, Ranking, Timeline).
- Bibliotecas locais de gráfico/exportação (`lib/`) — só eram usadas pelas
  telas do menu e não são mais necessárias.
- Continuam ativos: filtros de turno (Manhã/Tarde/Noite), filtro de data,
  cards, tabelas de produção, barra WMS × GET e alertas da tela principal.

## ⚠️ Observação importante sobre privacidade

O GitHub Pages gratuito só publica repositórios **públicos**: qualquer pessoa
que descubra o link consegue abrir a tela, que contém nomes de colaboradores
e números de produção. Antes de publicar, avalie com a gestão:

- Se os dados não podem ficar expostas publicamente, prefira:
  - repositório **privado** com GitHub Pro/Enterprise (Pages privado), ou
  - hospedagem interna (servidor da empresa/intranet) usando estes mesmos
    arquivos em qualquer servidor web estático.
- Evite compartilhar o link em grupos públicos; controle quem recebe o endereço.

## Publicação opcional pelo Git (quem tem o GitHub Desktop ou terminal)

```bash
cd painel-wms-b50
git init
git add .
git commit -m "Painel WMS B50 - tela principal"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/painel-wms-b50.git
git push -u origin main
```
Depois siga os passos 8–11 acima para habilitar o Pages.
