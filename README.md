# Drill Machine 🃏

O **Drill Machine** é um aplicativo desktop focado no estudo avançado e prático de poker GTO (Game Theory Optimal). Ele permite que jogadores treinem situações e cenários específicos repetidamente, construindo memória muscular e compreensão tática profunda de ranges e estratégias.

## 🚀 Funcionalidades Principais

* **Treinamento Interativo (Drills):** Treine decisões pré-flop e pós-flop contra diferentes posições e tamanhos de stack.
* **Cenários Personalizados (Criador de Drills):** Crie seus próprios cenários de treinamento personalizados através de uma interface visual amigável. Especifique ranges, ações disponíveis e frequências.
* **Gerenciador de Drills:** Importe, exporte e organize seus cenários de treinamento. Compartilhe arquivos `.bin` com outros estudantes ou treinadores.
* **Estatísticas Detalhadas:** Acompanhe seu progresso ao longo do tempo. Veja sua precisão por cenário (Accuracy %), EV (Expected Value) perdido e tempo de resposta. Conta com filtros robustos por período e categoria.
* **Drills de Linha (Line Drills):** Estude e repita sequências completas de ações contra jogadores "Regulares" ou "Recreativos" para lapidar sua estratégia exploratória.

## 💻 Requisitos do Sistema

Para garantir uma experiência fluida e sem travamentos, recomendamos os seguintes requisitos:

* **Sistema Operacional:** Windows 10 ou superior (64-bit).
* **Processador:** Intel Core i3 / AMD Ryzen 3 ou equivalente.
* **Memória RAM:** 4 GB (Mínimo) / 8 GB (Recomendado) para manter caches e banco de dados rodando suavemente.
* **Armazenamento:** 500 MB de espaço livre no disco rígido (SSD fortemente recomendado para o banco de dados embutido).
* **Resolução de Tela:** 1366 x 768 ou superior.

## 🛠 Como Instalar

1. Na seção de **Releases** deste repositório, baixe o arquivo de instalação executável (ex: `Drill Machine Setup X.X.X.exe`).
2. Dê um duplo clique no arquivo baixado.
3. Siga as instruções na tela do instalador NSIS. O aplicativo será instalado de forma automática, criando atalhos convenientes na sua área de trabalho e no Menu Iniciar.
4. O Drill Machine conta com **Updates Automáticos**. Sempre que uma nova versão estiver disponível, o aplicativo fará o download em segundo plano e atualizará sozinho no próximo login!

> **Nota sobre o Windows Defender (SmartScreen):** Como este aplicativo é distribuído de forma independente, o Windows pode exibir um alerta de "Fornecedor Desconhecido" na primeira execução do instalador. Basta clicar em **Mais Informações** e depois em **Executar assim mesmo**.

## 👨‍💻 Para Desenvolvedores

Se quiser contribuir ou rodar o projeto localmente:

### Tecnologias Utilizadas
* **Frontend:** React, Vite, React Router, Chart.js
* **Backend (Main Process):** Electron, Node.js
* **Banco de Dados:** SQLite (`better-sqlite3`) focado em altíssima performance local.

### Scripts Úteis

```bash
# Instala as dependências (Nota: compilação de binários nativos do SQLite exigirá ferramentas de build em C++)
npm install

# Roda o aplicativo em modo de desenvolvimento com hot-reload (Vite + Electron)
npm run dev

# Gera o instalador executável (NSIS) para distribuição final na pasta /release/
npm run make
```

---
*Desenvolvido por Grinder Poker Solutions. Todos os direitos reservados.*
