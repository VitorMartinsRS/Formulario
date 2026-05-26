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
Vitor Martins - (81)99271-0955 - vitorrsilveriomartins@gmail.com

🙏 Agradecimentos
Python e sua comunidade incrível

Tkinter pela simplicidade na criação de GUIs

Matplotlib pela biblioteca de visualização

Todos os usuários que forneceram feedback

⭐️ Se este projeto ajudou você, deixe uma estrela no GitHub! ⭐️
<img width="627" height="602" alt="image" src="https://github.com/user-attachments/assets/bf2a26c9-3c72-4bd1-a54b-5bdba4e89d79" />
<img width="508" height="547" alt="image" src="https://github.com/user-attachments/assets/2060501c-6fc1-4234-9525-d8e76ee393d9" />
<img width="509" height="549" alt="image" src="https://github.com/user-attachments/assets/3d43cabf-bf74-41be-9d39-888f4601d77d" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7ee27028-4fc4-4d36-8d85-2790cdd381d7" />



