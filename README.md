
Action: file_editor str_replace /app/README.md --old-str "# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)" --new-str "# 💰 Controle Financeiro Diário

Aplicativo web completo para controle financeiro diário de motoristas de aplicativos de delivery (Uber, 99, etc.).

## 🎯 Funcionalidades

### ✅ CRUD Completo
- **Criar** novos registros diários
- **Editar** registros existentes
- **Deletar** registros (com confirmação)
- **Visualizar** histórico completo em tabela

### 📊 Cálculos Automáticos
- **Custo do Combustível**: `(Km Percorrido ÷ Km/L) × Valor do Litro`
- **Lucro do Dia**: `Ganho do Dia - Custo do Combustível`

### 📈 Dashboard Interativo
Painel com 6 cards de indicadores:
- Total de Ganhos
- Lucro Líquido
- Gasto com Combustível
- Lucro Médio por Viagem
- Total de Km Rodado
- Lucro Diário Médio

### 📊 Gráficos
- **Evolução Financeira**: Gráfico de linha mostrando ganhos e lucro ao longo do tempo
- **Ganhos vs Custos**: Gráfico de barras comparando ganhos e custos diários

### 💾 Exportação
- **Excel (.xlsx)**: Exporta todos os registros com formatação
- **PDF**: Gera relatório em PDF com todos os dados

## 🎨 Design

- **Cores**: Verde (#10b981) e Azul (#3b82f6)
- **Estilo**: Glassmorphism (vidro translúcido com sombra suave)
- **Fontes**: Space Grotesk (títulos) e Inter (corpo)
- **100% Responsivo**: Funciona perfeitamente em celular, tablet e desktop
- **Animações**: Transições suaves nos botões e cards

## 🛠️ Tecnologias

### Backend
- **FastAPI**: Framework Python para API REST
- **MongoDB**: Banco de dados NoSQL
- **Motor**: Driver assíncrono para MongoDB
- **OpenPyXL**: Geração de arquivos Excel
- **ReportLab**: Geração de arquivos PDF

### Frontend
- **React**: Biblioteca JavaScript para UI
- **Shadcn/UI**: Componentes de interface moderna
- **Recharts**: Biblioteca para gráficos interativos
- **Axios**: Cliente HTTP para chamadas à API
- **Tailwind CSS**: Framework CSS utilitário
- **Sonner**: Notificações toast elegantes

## 📝 Campos do Registro

Cada registro diário contém:
- **Data**: No formato DD/MM/AAAA
- **Nº de Viagens**: Quantidade de corridas realizadas
- **Km Percorrido**: Total de quilômetros rodados
- **Km/L do Carro**: Consumo médio do veículo
- **Valor do Litro (R$)**: Preço do combustível
- **Horas Online**: Tempo disponível no aplicativo
- **Ganho do Dia (R$)**: Valor total recebido
- **Custo Combustível (R$)**: Calculado automaticamente
- **Lucro do Dia (R$)**: Calculado automaticamente

## 🚀 Como Usar

### Criar Novo Registro
1. Clique no botão \"**Novo Registro**\" no canto superior direito
2. Preencha todos os campos do formulário
3. Clique em \"**Salvar**\"
4. O custo de combustível e lucro serão calculados automaticamente

### Editar Registro
1. Na tabela \"**Histórico Completo**\", clique no ícone de **lápis** (✏️) na linha do registro
2. Modifique os campos desejados
3. Clique em \"**Atualizar**\"

### Deletar Registro
1. Na tabela \"**Histórico Completo**\", clique no ícone de **lixeira** (🗑️) na linha do registro
2. Confirme a exclusão na janela de confirmação
3. O registro será removido permanentemente

### Exportar Dados
- **Excel**: Clique no botão \"**Excel**\" no cabeçalho para baixar `.xlsx`
- **PDF**: Clique no botão \"**PDF**\" no cabeçalho para baixar `.pdf`

## 📊 Armazenamento

Os dados são armazenados no **MongoDB**, um banco de dados NoSQL persistente e seguro. Seus registros não serão perdidos mesmo após fechar o navegador ou reiniciar o sistema.

---

**Desenvolvido com ❤️ usando FastAPI + React + MongoDB**"
Observation: 
 Summary: ## Edit Task Complete

The README.md file only contains 2 lines:
```
# Here are your Instructions

```

The specified old_str content (Create React App documentation) does not exist in this file. The file appears to be a minimal template with just a header. No replacement was needed as the target content was not found in the file.
