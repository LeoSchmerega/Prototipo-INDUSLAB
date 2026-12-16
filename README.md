# Protótipo Induslab: cotação e formulários

Protótipo das telas de **cotação** e dos **formulários de cadastro e cotação** do site da
[Induslab](https://www.induslab.com.br), distribuidora de produtos para laboratório com matriz em Londrina (PR).

A loja (Magento 2, gerida pela Bis2Bis) **não vende com preço nem permite compra direta**. O cliente
monta uma lista de produtos, envia a cotação, e o comercial responde com a proposta. Esse fluxo
usa o módulo **Cart2Quote**.

O objetivo deste protótipo é aprovar as telas com a direção e o comercial antes da implementação pela Bis2Bis.

---

## Duas apresentações

A página inicial (`index.html`) leva a duas apresentações.

### 1. Fluxo de cotação
O caminho do cliente **logado**, do carrinho até o envio ao comercial. A barra do protótipo tem
os botões **Anterior** e **Próximo**.

| Tela | Arquivo | Etapa |
|---|---|---|
| 1 de 4 · Mini-carrinho | `fluxo/carrinho.html` | — |
| 2 de 4 · Página de cotação (revisar itens) | `fluxo/cotacao.html` | 1 Itens |
| 3 de 4 · Seus dados (formulário) | `formularios/cotacao.html?fluxo` | 2 Seus dados |
| 4 de 4 · Envio ao comercial | `fluxo/enviado.html` | 3 Envio ao comercial |

### 2. Formulários
Os dois formulários isolados, com abas na barra do protótipo: `formularios/cadastro.html` e
`formularios/cotacao.html`.

**O formulário de cotação é um arquivo só.** Com `?fluxo` no endereço, ele aparece como etapa
do fluxo: com o header do site, as etapas, o resumo dos itens, e o envio leva para a tela 4. Sem
`?fluxo`, ele aparece sozinho, com a confirmação na própria página.

---

## Estrutura

```
/
├── index.html              Página inicial do protótipo
├── README.md
├── css/
│   ├── base.css            Cores, reset, barra do protótipo, header, etapas, botão principal
│   ├── inicio.css          Página inicial
│   ├── carrinho.css        Mini-carrinho
│   ├── cotacao.css         Página de cotação
│   ├── enviado.css         Envio ao comercial
│   └── formularios.css     Formulários (prefixo if-)
├── js/
│   └── formularios.js      Máscaras, validações, ViaCEP, CNPJá, anexos (JS puro)
├── img/                    Fotos dos produtos de exemplo (fundo branco)
├── fluxo/
│   ├── carrinho.html
│   ├── cotacao.html
│   └── enviado.html
└── formularios/
    ├── cadastro.html
    └── cotacao.html
```

Todas as páginas carregam o `base.css` e depois o CSS da própria tela.

---

## Decisões do fluxo

- **Login obrigatório** para cotar qualquer produto. A página de cotação mostra "Cotando como".
- **Sem cálculo de frete.** Frete, prazo e condições vêm na proposta do comercial.
- **Sem promessa de prazo de resposta.** O comercial avisa.
- **A página de cotação só revisa os itens.** Endereço, faturamento e observações ficam no formulário (etapa 2).
- **Sem preço em nenhuma tela.** No lugar do valor aparece o SKU.

---

## Padrões visuais

- Fonte: Arial, Helvetica, sans-serif
- Paleta: `#16264D` · `#1F3466` · `#2F4A8B` (principal) · `#9FB3E0` · `#D6DEEF` · `#E8EDF7` · `#F4F6FA`
- Texto `#374151` · título `#1F2937` · secundário `#6B7280` · borda `#E3E6EC` · ok `#11806A` · erro `#C62828`
- Prefixos: `h3-` para as telas da loja e `if-` para os formulários
- Etapas iguais em todas as telas do fluxo: as concluídas ficam com ✓ verde e viram link
- Responsivo: 1366px, 1024px, 680px e 390px

---

## Como visualizar

- **Local:** abra a pasta no VS Code e rode o Live Server em `index.html`.
- **Online:** pelo GitHub Pages, publicado a partir da branch `main`, pasta `/ (root)`.

Os nomes de pastas e arquivos não têm acento nem espaço, para os links funcionarem no GitHub Pages.

---

## Notas para a Bis2Bis

1. A **barra do protótipo** (`.h3-proto`), o **header simplificado** e a **página inicial** existem só para a apresentação e não vão para o site.
2. No `formularios.js`, o ponto de integração é o evento `if:valido`, disparado quando o formulário passa na validação. O bloco "Demonstração de sucesso" no final do arquivo deve ser removido.
3. Com o cliente logado, a identificação do formulário de cotação deve vir preenchida com os dados do cadastro.
4. Na tela 4, trocar o número da cotação, os itens e os dados pelos valores reais do Cart2Quote.
5. Confirmar se o Cart2Quote tem a área "Minhas cotações" na conta do cliente (botão da tela 4).
6. Alinhar a cor principal do tema (`#3762AB`) para `#2F4A8B`.

---

**Induslab** · 0800 444 0009 · [induslab.com.br](https://www.induslab.com.br)
