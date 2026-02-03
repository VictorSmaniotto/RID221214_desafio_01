# Desafio 01 - Landing Page de Arquitetura

## 🔗 Links

- **Planilha**: https://docs.google.com/spreadsheets/d/1jH621k2Fx6O3168-QmxCLn_Ugruxsz-HGaaUYSjyMsY/edit?usp=sharing
- **URL**: https://earnest-scone-3195e2.netlify.app/

## 🚀 Tecnologias Utilizadas

- **HTML5**: Estrutura semântica da página
- **CSS3**: Estilização com variáveis CSS e nested CSS
- **JavaScript**: Arquivo preparado para futuras funcionalidades
- **SheetMonkey API**: Integração do formulário para coleta de dados

## 📁 Estrutura do Projeto

```
desafio_01/
│
├── index.html          # Página principal
├── css/
│   └── style.css       # Estilos da aplicação
├── js/
│   └── script.js       # Scripts JavaScript (preparado para uso)
├── img/
│   └── exemplo.svg     # Imagem do projeto arquitetônico
└── README.md           # Documentação do projeto
```

## 🎨 Características do Design

### Paleta de Cores
- **Dark**: `#303030` - Usado no header e footer
- **Light**: `#F9F9F9` - Fundo da seção de métricas
- **White**: `#FFFFFF` - Textos claros
- **Accent**: `#C07212` - Botão de call-to-action

### Tipografia
- Fonte: Inter (sans-serif)
- Tamanhos variados para hierarquia visual

### Seções da Página

1. **Header**: 
   - Título principal e subtítulo
   - Fundo escuro para criar impacto visual

2. **Métricas** (#metricas):
   - Display flex com 3 indicadores principais
   - Fundo claro para contraste
   - Números destacados em grande tamanho

3. **História** (#historia):
   - Layout com texto e imagem lado a lado
   - Apresenta a trajetória da empresa desde 2002
   - Imagem ilustrativa de projeto arquitetônico

4. **Footer com Formulário**:
   - Formulário de contato integrado
   - Campos: Nome e E-mail
   - Botão com cor de destaque (#C07212)
   - Integração com SheetMonkey API para armazenamento de dados

## 🔧 Funcionalidades

### Formulário de Contato
- Captura nome e e-mail do visitante
- Registra data e hora do envio automaticamente
- Envia dados para API do SheetMonkey
- Action: `https://api.sheetmonkey.io/form/sGUqsFVVheG66c32qhevPv`


