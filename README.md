# Convivência Escolar · IFSC Câmpus Lages

Página única que reúne as informações principais de três documentos do câmpus, organizadas para **estudantes, famílias e professores**:

- **Manual da Família 2027**: horários, frequência, saídas antecipadas, avaliação, assistência estudantil e transporte.
- **Código de Convivência Discente** (Res. CEPE/IFSC nº 63/2025 e nº 93/2026): direitos, deveres, gravidade das condutas, medidas e fluxo de uma ocorrência.
- **Uso do celular** (Res. CEPE/IFSC nº 67/2025 e Lei nº 15.100/2025): regras, exceções, guarda do aparelho e orientações para professores.

A página é um resumo para consulta rápida e **não substitui os documentos oficiais**.

## Como abrir

Abra o `index.html` no navegador. A página não precisa de instalação nem de servidor.

Mantenha a estrutura de pastas como está: a página carrega o logo, o favicon e os documentos para download por caminhos relativos.

## Arquivos

```
ccd/
├── index.html              página completa (HTML, CSS e JavaScript no mesmo arquivo)
├── logo.png                logo oficial do IFSC Câmpus Lages (cabeçalho; no rodapé, em branco por filtro de CSS)
├── favicon.png             favicon quadrado 192×192 com o símbolo do IF (aba do navegador e ícone no celular)
├── README.md               este arquivo
└── arquivos/               documentos oficiais oferecidos para download na página
    ├── Manual_da_Familia.pdf
    ├── Resolucao_63_2026.pdf
    ├── Resolucao_67_2025.pdf
    ├── Resolucao_93_2026.pdf
    └── Guia_Uso_do_Celular.docx
```

| Arquivo em `arquivos/` | Documento | Na página |
|---|---|---|
| `Manual_da_Família.pdf` | Manual da Família 2027 · IFSC Lages | Card de download |
| `Resolucao_63_2026.pdf` | Res. CEPE/IFSC nº 63/2025 · Código de Convivência Discente | Card de download |
| `Resolucao_67_2025.pdf` | Res. CEPE/IFSC nº 67/2025 · Uso de celulares e aparelhos eletrônicos | Card de download |
| `Resolucao_93_2026.pdf` | Res. CEPE/IFSC nº 93/2026 · Fluxos e procedimentos do Código | Card de download |
| `Guia_Uso_do_Celular.docx` | Guia de uso do celular para professores (Comissão de Ensino) | Fonte do conteúdo; sem card |

> O arquivo `Resolucao_63_2026.pdf` contém a Resolução nº 63 de **2025**; o ano no nome do arquivo está diferente.

### Documentos para download

A seção **Documentos** (`id="documentos"`) tem um card por PDF. Para trocar um documento, substitua o arquivo em `arquivos/` mantendo o nome. Se o nome mudar, atualize o `href` do botão **Baixar** e o tamanho exibido no card.

Nomes com acento precisam ser codificados no link: `Manual_da_Família.pdf` aparece como `Manual_da_Fam%C3%ADlia.pdf` no `href`.

## Seleção de perfil

A barra **"Ver como"**, no topo, filtra o conteúdo por público: Todos, Estudante, Família ou Professor(a). A escolha fica salva no navegador.

Para enviar a cada público um link que já abre no perfil certo, use o parâmetro `perfil`:

```
index.html?perfil=aluno
index.html?perfil=familia
index.html?perfil=professor
```

O parâmetro pode ser combinado com uma seção, por exemplo `index.html?perfil=professor#celular`.

## Como editar o conteúdo

Todo o texto está no `index.html`. As seções têm estes `id`: `essencial`, `manual`, `codigo`, `celular`, `documentos` e `contatos`.

**Público de cada bloco.** O atributo `data-p` diz para quem cada bloco aparece:

```html
<div class="card" data-p="familia aluno">…</div>
```

- Um bloco **sem** `data-p` aparece em todos os perfis.
- Um bloco com `data-p` só aparece nos perfis listados, separados por espaço: `aluno`, `familia` ou `professor`.
- No modo **Todos**, tudo aparece, menos as listas de "O essencial" de cada perfil.

**"O essencial".** No início da página há uma lista curta de pontos para cada perfil, em `<div class="ess-lista" data-p="…">`. Ao mudar uma regra importante, atualize essa lista também.

**Componentes reutilizáveis:**

| Classe | Uso |
|---|---|
| `card` | Cartão de conteúdo (`card destaque` para fundo verde-claro) |
| `aviso info` / `aviso atencao` / `aviso alerta` | Caixa de aviso verde, âmbar ou vermelha |
| `lista-check` / `lista-x` | Lista com marcador ✓ ou ✗ |
| `passos` (em `<ol>`) | Passo a passo numerado; `<span class="prazo">` marca um prazo |
| `grid g2` / `grid g3` | Grade de 2 ou 3 colunas (vira 1 coluna no celular) |
| `details.faq` | Pergunta frequente que abre e fecha |

**Cores.** As cores da identidade visual ficam em variáveis no início do CSS (`--verde`, `--verde-700`, `--verde-900`, `--vermelho` etc.).

## Pendências do Manual da Família

O manual ainda é um rascunho. Estes pontos ficaram de fora ou foram simplificados e devem ser revistos quando forem definidos:

- [ ] Roupas específicas para educação física e laboratórios: aguarda confirmação da Comissão de Ensino.
- [ ] Empréstimo de material na biblioteca: aguarda confirmação da Comissão de Ensino.
- [ ] Sistema de autorização de saída antecipada: se for adotado, substitui as orientações atuais (WhatsApp, e-mail ou declaração).
- [ ] QR Codes de entrega de atestados e de justificativa de entradas tardias: hoje a página usa o link da página do Registro Acadêmico.
- [ ] Documentos aceitos no edital da Assistência Estudantil 2027 (CadÚnico).

## Publicação

Por ser um arquivo estático, a página pode ser hospedada em qualquer servidor web ou serviço de páginas estáticas. Envie juntos o `index.html`, o `logo.png`, o `favicon.png` e a pasta `arquivos/`. O `.docx` só precisa ir se ele também for oferecido para download.

A fonte Open Sans é carregada do Google Fonts. Sem internet, o navegador usa uma fonte do sistema.

## Revisão

Revise a página sempre que mudar algum destes itens:

- uma resolução citada;
- o Manual da Família do ano letivo;
- os contatos, coordenações de curso ou horários do câmpus.
