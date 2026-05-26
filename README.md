# 💰 Sistema de Controle Financeiro

Um sistema desktop completo para gerenciamento de finanças pessoais, desenvolvido em Python com interface gráfica intuitiva e dashboard interativo.

![Python Version](https://img.shields.io/badge/Python-3.7%2B-blue)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Funcionalidades

### 📝 Gerenciamento de Transações
- **Adicionar Entradas** (Salário, Freelance, Investimentos, Vendas, Outros)
- **Adicionar Saídas** (Alimentação, Transporte, Moradia, Lazer, Saúde, Educação, Assinaturas, Outros)
- Registro com data, descrição, valor e categoria
- Validação de dados e tratamento de erros

### 📊 Dashboard Financeiro
- **Cards informativos** com totais de entradas, saídas, saldo e quantidade de transações
- **Filtros por período** (data início/fim)
- **Filtros por tipo** (Todos/Entradas/Saídas)
- **Gráficos interativos:**
  - Pizza: Distribuição de entradas por categoria
  - Pizza: Distribuição de saídas por categoria
  - Barras: Comparativo entradas vs saídas por categoria
  - Linha: Evolução do saldo acumulado
- **Tabela detalhada** com todas as transações

### 💾 Persistência de Dados
- Armazenamento em arquivo CSV
- Dados salvos localmente
- Backup automático

## 🚀 Como Executar

### Pré-requisitos
```bash
Python 3.7 ou superior
pip (gerenciador de pacotes Python)
Instalação das Dependências
bash
pip install matplotlib
Execução
bash
python financeiro.py
🎯 Como Usar
1. Adicionar uma Entrada
Clique em "💵 Nova Entrada"

Preencha descrição, valor, categoria e data

Clique em "Salvar"

2. Adicionar uma Saída
Clique em "💸 Nova Saída"

Preencha descrição, valor, categoria e data

Clique em "Salvar"

3. Visualizar Dashboard
Clique em "📊 Dashboard"

Use os filtros para personalizar a visualização

Analise os gráficos e a tabela de transações

📁 Estrutura do Projeto
text
controle-financeiro/
│
├── financeiro.py          # Arquivo principal do sistema
├── transacoes.csv         # Banco de dados das transações (gerado automaticamente)
└── README.md              # Documentação
🛠️ Tecnologias Utilizadas
Python 3.7+ - Linguagem principal

Tkinter - Interface gráfica nativa

Matplotlib - Geração de gráficos

CSV - Persistência de dados

Datetime - Manipulação de datas

🎨 Funcionalidades em Detalhe
Interface Principal
Design moderno com cores intuitivas (verde para entradas, vermelho para saídas)

Botões grandes e responsivos

Centralização automática das janelas

Experiência otimizada para desktop

Sistema de Categorias
Entradas:

💵 Salário

🎯 Freelance

📈 Investimentos

🛒 Vendas

📦 Outros

Saídas:

🍔 Alimentação

🚗 Transporte

🏠 Moradia

🎮 Lazer

🏥 Saúde

📚 Educação

📺 Assinaturas

📌 Outros

Dashboard Analytics
Atualização em tempo real

Filtros por período e tipo

Visualização de evolução financeira

Comparativo detalhado por categoria

🔄 Próximas Atualizações (Roadmap)
Exportar relatórios em PDF/Excel

Backup automático

Gráficos mais interativos

Categorias personalizáveis

Múltiplas contas/usuários

Modo escuro/claro

Notificações e lembretes

Planejamento mensal/orçamento

🤝 Contribuições
Contribuições são bem-vindas! Sinta-se à vontade para:

Fazer um Fork do projeto

Criar uma branch para sua feature (git checkout -b feature/AmazingFeature)

Commit suas alterações (git commit -m 'Add some AmazingFeature')

Push para a branch (git push origin feature/AmazingFeature)

Abrir um Pull Request

📝 Licença
Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

📞 Contato
Seu Nome - @seutwitter - seuemail@exemplo.com

Link do Projeto: https://github.com/seuusuario/controle-financeiro

🙏 Agradecimentos
Python e sua comunidade incrível

Tkinter pela simplicidade na criação de GUIs

Matplotlib pela biblioteca de visualização

Todos os usuários que forneceram feedback

⭐️ Se este projeto ajudou você, deixe uma estrela no GitHub! ⭐️

text

Este README inclui:

1. **Título e badges** - Mostra versões e licenças
2. **Funcionalidades** - Lista completa do que o sistema faz
3. **Como executar** - Instruções claras de instalação
4. **Como usar** - Guia passo a passo
5. **Estrutura do projeto** - Organização dos arquivos
6. **Tecnologias** - Stack utilizada
7. **Detalhamento** - Explicação mais profunda das features
8. **Roadmap** - Futuras melhorias
9. **Contribuição** - Como ajudar no projeto
10. **Licença e contato** - Informações legais e sociais

Você pode personalizar substituindo as informações de contato, adicionar screenshots do sistema e incluir um arquivo `LICENSE` se desejar tornar o repositório público com licença MIT.
