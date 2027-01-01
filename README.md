# Finanças da Casa — versão 3.4 (método do diário)

A partir da versão 3.0 o app segue o método do diário:

- **Cinco tipos de lançamento**, como no app do Breno: Entradas, Saídas (contas que saem da conta), Diários (gastos do dia a dia), Economias (o que vão guardar) e Cartão (assinaturas e parcelas que vêm na fatura). O Cartão saiu na 3.1 e voltou na 3.4.
- **Diário do mês** = (entradas − saídas − cartão − economias) ÷ dias do mês. Pode ser calculado sozinho ou fixado em Menu › Valor do diário.
- **Saldos:** uma linha por dia, com o saldo previsto até o fim do mês. A cor do saldo funciona como termômetro (verde, amarelo, vermelho). O filtro troca a coluna do meio entre os cinco tipos. Toque num dia para ver e editar os lançamentos dele.
- **Totais:** Performance (sobrou dinheiro), Economizado (contra o ideal, 20% por padrão), Custo de vida e Diário médio, mais as movimentações do mês.
- **Tags:** mostram para onde foram os diários. Não têm limite próprio.
- **Menu:** o que repete todo mês (entradas, saídas, cartão, economias), saldo inicial, diário, ideal de economia, tags, pessoas, aparência, exportação e conexão.

Os dados ficam em `diario.json` no repositório de dados (o mesmo token de antes). O arquivo `financas.json` da versão 2 continua lá, sem mudanças. A versão 2 completa está no histórico do Git (commit 5c474c2).

Compras do dia a dia no cartão entram como **Diário**. Assinaturas e parcelas que vêm na fatura entram como **Cartão**, no dia em que vencem. Não lancem o pagamento da fatura.

O cartão **Primeiros passos** some quando houver ao menos uma entrada e uma saída que repetem e o saldo inicial estiver informado (pode ser zero). Também dá para escondê-lo antes.

---

# Finanças da Casa

App de orçamento doméstico do casal. A ideia central: **antes de o ciclo começar, cada real da renda recebe um destino** (contas fixas, limite de cada categoria e metas). Durante o ciclo, cada gasto é lançado na hora e o app mostra quanto ainda resta em cada categoria.

- Funciona no navegador do celular e do computador, e pode ser instalado na tela inicial.
- Os dados ficam num repositório **privado** (`financas-dados`), no arquivo `financas.json`. Este repositório (`financas-app`) é público e contém **só o código**, sem nenhum valor real.
- Os dois aparelhos veem os mesmos dados: o app grava pela API do GitHub e confere atualizações a cada 20 segundos e sempre que é aberto.
- Sem internet, os lançamentos ficam guardados no aparelho e sobem quando a conexão volta.

## Como funciona o ciclo

O ciclo acompanha a fatura do cartão: **do dia 26 ao dia 25**. "Dezembro/2026" vai de 26/11 a 25/12, cuja fatura vence em 01/01.

- Compras parceladas: cada parcela conta no ciclo em que cai na fatura. O painel mostra quanto dos próximos ciclos já está comprometido.
- Rendas e contas fixas seguem o mês do calendário: em "Dezembro/2026" entram o salário de 15/12 e 31/12 e as contas de 10, 15 e 30/12. A fatura que vence em 01/01 é paga com o salário de 31/12.

## Telas

| Tela | Para quê |
|---|---|
| **Início** | Quanto ainda pode gastar (total e por dia), saldo de cada categoria, checklist das contas fixas, fatura projetada |
| **+** (botão verde no centro da barra) | Lançar um gasto: valor, categoria, forma de pagamento, parcelas. Avisa antes se o gasto vai estourar a categoria |
| **Extrato** | Lançamentos do ciclo, com filtro por categoria. Toque para editar ou excluir |
| **Planejar** | Orçamento do ciclo: rendas, rendas extras (13º, férias), contas fixas, limites e metas. O contador "Falta distribuir" precisa chegar a zero |
| **Metas** | Caixinhas (reserva, viagem, provisão anual), guardar/retirar e o **fechamento do ciclo** (registra os aportes e manda a sobra para uma caixinha) |
| **Ajustes** (engrenagem no topo) | Quem está usando o aparelho, valores padrão (categorias, contas fixas, rendas, caixinhas, formas de pagamento), exportação para Excel e conexão |

## Instalação (uma vez só)

### 1. Publicar o app (GitHub Pages)
No repositório `financas-app`: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
Em um ou dois minutos o app estará em `https://SEU-USUARIO.github.io/financas-app/`.

### 2. Criar um token de acesso para cada aparelho
No GitHub: **foto do perfil → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.

- **Token name:** ex.: `financas – celular Ícaro`
- **Expiration:** a validade que preferir (quando vencer, gere outro e cole em Ajustes)
- **Repository access:** *Only select repositories* → `financas-dados`
- **Permissions → Repository permissions → Contents:** *Read and write*

Gere um token por aparelho. Se um celular for perdido, basta revogar o token dele.

### 3. Conectar cada aparelho
Abra o endereço do app, preencha **usuário do GitHub**, repositório `financas-dados` e o **token**, e escolha quem está usando o aparelho.

Para instalar como aplicativo:
- **iPhone (Safari):** botão Compartilhar → *Adicionar à Tela de Início*
- **Android (Chrome):** menu ⋮ → *Instalar app* (ou *Adicionar à tela inicial*)

## Rotina sugerida

1. **Antes do dia 26:** abrir *Planejar* no ciclo novo, conferir rendas e contas fixas e ajustar os limites até "Falta distribuir" chegar a zero. Renda extra (13º, férias, honorários) entra em *+ Renda extra* e precisa ser distribuída também.
2. **Na hora do gasto:** botão **+**. Leva poucos segundos e mostra quanto sobra na categoria.
3. **Quando estourar:** *Remanejar entre categorias*, tirando de onde sobrou.
4. **Contas fixas:** marcar ✓ quando pagar.
5. **Dia 25 ou logo depois:** *Metas → Fechar ciclo*. Os aportes planejados são registrados nas caixinhas e a sobra (ou o estouro) vai para a caixinha escolhida.

## Detalhes técnicos

- Um único arquivo `index.html` (HTML, CSS e JavaScript puro, sem dependências), mais `sw.js` (funcionamento offline) e `manifest.webmanifest` (instalação).
- Valores guardados em **centavos** (inteiros), para evitar erro de arredondamento.
- Cada alteração é uma operação reaplicável. Se os dois gravarem ao mesmo tempo, o GitHub recusa a versão desatualizada, o app baixa a nova e reaplica as suas alterações, sem perder lançamentos.
- O token fica salvo apenas no navegador do aparelho e só é enviado para `api.github.com`.
- Há um **modo demonstração** (dados fictícios, só no aparelho) para testar sem conectar.

## Novidades da versão 2.4

- Ajustes em lista agrupada (Orçamento, Cartões e contas, App, Zona de cuidado), com ícones e totais.
- Cada opção abre a sua tela, com "‹ Ajustes" para voltar (o voltar do celular também funciona) e o botão + para adicionar.
- Tocar num item abre o formulário de edição, com interruptores no lugar das caixinhas e Excluir.

## Novidades da versão 2.3

- **Posso comprar?** (no Início e em Metas): informe o que quer comprar, o preço, como pensa pagar e se é necessidade, vontade ou impulso. O app diz se cabe, mostra os caminhos (cortar gastos, tirar das metas ou juntar e comprar à vista), a previsão do dinheiro guardado e já ajusta o planejamento ou cria a meta.
- **Início reorganizado**: renda, gastos e metas no cartão do topo; grupos "Agora" e "Este mês"; ritmo comparado com o ciclo anterior; "Esta semana" com entradas, contas e faturas.
- **Metas com prazo** (Ajustes › Caixinhas): o app avisa quando uma meta atrasa e oferece como recuperar. Metas marcadas como protegidas não são usadas pelo simulador.
- **Importar fatura ou extrato** (Extrato ou Ajustes): arquivos CSV ou OFX, lidos no próprio aparelho e descartados em seguida (o arquivo não é enviado nem guardado; só os lançamentos ficam no app). O app reconhece categorias, pergunta o que não souber, evita duplicados e lembra as respostas.
- **Modo claro e escuro**: botão de sol e lua no topo, ao lado da engrenagem. Em Ajustes › Aparência dá para voltar a seguir o celular. Vale para cada aparelho.

## Versão 4.0 — telas do app do Breno

- **Cinco tipos de movimentação**: entrada, saída, diário, economia e gasto com cartão. O filtro "todas" mostra tudo junto.
- **Previsão de diário** (Menu → previsão de diário): vocês listam os gastos do dia a dia que costumam ter (mercado, gasolina, lanche…). O total é dividido por 30 dias (ou pelos dias do mês) e vira a previsão diária. Até hoje contam os diários reais; nos dias que faltam, conta a previsão.
- **Cartões de crédito** (Menu → cartões): cada cartão tem dia de fechamento e de vencimento. Um gasto com cartão sai do saldo **no dia do vencimento da fatura**, não no dia da compra. Compra feita depois do fechamento vai para a fatura seguinte.
- **Check-in do dia**: toque no dia para ver os lançamentos e marcar que conferiram.
- **Horizonte de saldos** (ícone de grade no topo): 12 meses com semáforo de cores.
- **Totais**: performance (E − S − D − E − C − previsão), economizado, custo de vida (S + D + C + previsão) e diário médio. Tocando em cada um, aparece a visão por ano.
- **Gestos**: tocar e segurar num dia lança naquele dia; arrastar a tabela para os lados troca o tipo mostrado.
- **Tutorial** de 7 passos na primeira abertura (reabre em Menu → ajuda).

