# Projeto Gerador de Certificado

## Descrição

Este é um projeto de introdução ao Angular, desenvolvido como um gerador de certificados. O projeto demonstra conceitos básicos de componentes em Angular, com foco em estilização utilizando CSS. Inclui componentes como Navbar, botões primários e secundários, lista de certificados e lista de atividades.

## Tecnologias Utilizadas

- **Angular**: Versão 19
- **Node.js**: Versão 22
- **Bootstrap**: Para estilização e componentes de UI
- **HTML2Canvas**: Para geração de imagens dos certificados
- **UUID**: Para geração de identificadores únicos

## Componentes Principais

- **Navbar**: Navegação principal da aplicação
- **Botões Primários e Secundários**: Componentes reutilizáveis para ações
- **Lista de Certificados**: Exibição e gerenciamento de certificados
- **Lista de Atividades**: Gerenciamento de atividades relacionadas aos certificados
- **Formulário de Certificados**: Para criação e edição de certificados

## Como Rodar o Projeto

### Pré-requisitos

- Node.js versão 22
- Angular CLI instalado globalmente (`npm install -g @angular/cli`)

### Passos para Execução

1. Clone o repositório:
   ```
   git clone https://github.com/SEU_USERNAME/gerador-certificado.git
   cd gerador-certificado
   ```

2. Instale as dependências:
   ```
   npm install
   ```

3. Execute o servidor de desenvolvimento:
   ```
   ng serve
   ```

4. Abra o navegador e acesse `http://localhost:4200`

## Fontes Utilizadas

- **Inter**: Fonte principal utilizada no projeto, aplicada via CSS no arquivo `src/styles.css`.

## Ícones Utilizados

O projeto utiliza ícones da biblioteca **Phosphor Icons** (https://phosphoricons.com/), implementados através de classes CSS:

- `ph ph-medal`: Ícone de medalha (usado na navbar para lista de certificados)
- `ph ph-circles-three-plus`: Ícone de círculos com mais (usado na navbar para formulário)
- `ph ph-certificate`: Ícone de certificado
- `ph ph-plus`: Ícone de adição
- `ph ph-warning-circle`: Ícone de aviso
- `ph ph-download-simple`: Ícone de download
- `ph ph-arrow-left`: Ícone de seta para esquerda

## Estrutura do Projeto

```
gerador-certificado/
├── src/
│   ├── app/
│   │   ├── _components/          # Componentes reutilizáveis
│   │   │   ├── navbar/
│   │   │   ├── primary-button/
│   │   │   ├── secondary-button/
│   │   │   └── ...
│   │   ├── _services/            # Serviços da aplicação
│   │   ├── interfaces/           # Interfaces TypeScript
│   │   └── pages/                # Páginas da aplicação
│   └── styles.css                # Estilos globais
├── package.json
└── angular.json
```

## Funcionalidades

- Criação, edição e exclusão de certificados
- Geração de certificados em formato de imagem
- Interface responsiva com Bootstrap
- Navegação entre páginas usando Angular Router

## Deploy da Aplicação

A aplicação foi implantada na plataforma **Netlify**. Você pode acessar a versão publicada em: [https://geradorcertificadoapp.netlify.app/](https://geradorcertificadoapp.netlify.app/)

Para fazer o deploy em Netlify:
1. Faça o build da aplicação: `ng build --prod`
2. Conecte o repositório GitHub ao Netlify
3. Configure o comando de build como `ng build --prod` e o diretório de publicação como `dist/gerador-certificado`

## Contribuição

Para contribuir com o projeto:

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## Licença

Este projeto é parte de um curso de introdução ao Angular e está disponível sob a licença MIT.
