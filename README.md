# InvestStart — Tela de Acesso

Tela de login do **InvestStart**, uma fintech de educação financeira voltada para jovens.
Projeto desenvolvido para a disciplina de Front-end do curso de Análise e
Desenvolvimento de Sistemas (FIAP).

A partir das telas desenhadas na Fase 2 do projeto, esta entrega recria a tela de
acesso utilizando HTML, CSS e Tailwind CSS, com foco em layout responsivo e boas
práticas de organização de código.

## Tecnologias

- HTML5 (marcação semântica)
- CSS3 (estilos próprios e microinterações)
- Tailwind CSS via Play CDN

## Estrutura do projeto

```
investstart-fintech/
├── index.html          # Estrutura da tela de login
├── css/
│   └── styles.css       # Fonte, variáveis e microinterações
├── assets/
│   └── img/             # Imagens do projeto (se houver)
├── README.md
└── .gitignore
```

## Como executar

1. Faça o download ou clone deste repositório.
2. Abra o arquivo `index.html` diretamente no navegador.

> É necessário estar conectado à internet, pois o Tailwind CSS e a fonte Inter
> são carregados via CDN.

## Funcionalidades da tela

- Layout dividido em duas colunas (apresentação da marca + formulário de acesso).
- Responsividade para dispositivos mobile: as colunas se reorganizam em telas menores.
- Microinterações: destaque de foco nos campos, transições no botão e nas abas.
- Acessibilidade: rótulos associados aos campos, foco visível por teclado e
  suporte a `prefers-reduced-motion`.

## Autor

Vitor Rodrigues — ADS / FIAP