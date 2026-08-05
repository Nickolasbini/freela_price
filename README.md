# 🎬 FreelaPrice - Gerado 100% via IA (Claude Free)

> **Projeto desenvolvido sem escrever uma linha de código manual, utilizando apenas engenharia de prompt no Claude (versão gratuita) através do recurso Artifacts.**

Este repositório contém os arquivos de prompt e o código-fonte gerado durante o vídeo publicado no canal [Vídeo Completo](https://youtu.be/BeZmOqY47-0), onde documentei o processo de construção de uma aplicação web completa atuando no papel de **AI Engineer / Supervisor de IA**, sem alterar o código diretamente.

---

## 📌 Sobre o Projeto

O **FreelaPrice** é um sistema leve de gestão e cálculo de propostas comerciais voltado para freelancers. Ele permite calcular custos de projetos com múltiplos serviços, aplicar margens de urgência, dar descontos e gerar um texto formatado em um clique para envio direto via WhatsApp.

### ⚡ Funcionalidades
- **Cadastro de Clientes:** Vinculação rápida de clientes às propostas.
- **Múltiplos Itens de Serviço:** Adição dinâmica de tarefas com estimativa de horas e valor/hora individual.
- **Cálculo de Margem & Urgência:** Aplicação automática de taxas de urgência (Normal, Urgente +15%, Muito Urgente +30%) e descontos percentuais.
- **Dashboard de Métricas:** Visualização do valor médio por proposta, total de propostas e taxa de aprovação usando propriedades computadas (`computed`).
- **Histórico & Status:** Controle de status (Rascunho, Enviada, Aprovada, Rejeitada) com busca e filtros.
- **Gerador de Mensagem WhatsApp:** Formatação automática do resumo comercial pronto para cópia.

---

## 🛠️ Stack Técnica Gerada

A aplicação foi estruturada pela IA em um **Single File Component HTML** para rodar diretamente no navegador sem necessidade de *build step* ou *node_modules*:

- **Vue.js 3** (Composition API via CDN)
- **Tailwind CSS** (via CDN)
- **HTML5 & JavaScript (ES6+)**

---

## 📂 Estrutura do Repositório

```text
.
├── index.html       # Aplicação completa (HTML + Vue 3 + Tailwind CSS)
├── prompt.txt       # Sequência exata de prompts utilizados com a IA
└── README.md        # Documentação do repositório
```

🚀 Como Executar

Como o projeto é um arquivo único estático, você não precisa de npm install ou gerenciadores de pacote.

    Clone o repositório:
    Bash

    git clone git@github.com:seu-usuario/freelaprice.git

    Abra o arquivo index.html diretamente no seu navegador.

    (Opcional) Para testar o botão de copiar mensagem do WhatsApp perfeitamente, sirva o arquivo usando um servidor local simples (ex: extensão Live Server do VS Code ou python -m http.server).

🧠 Aprendizados & Engenharia de Prompt

O objetivo principal desta demonstração foi testar a capacidade da versão gratuita do Claude em atuar como um agente de software:

    Prompt Único x Contexto: Como detalhar requisitos funcionais, regras de cálculo e restrições técnicas no primeiro prompt reduz a necessidade de refatorações complexas.

    Debugging por Descrição: O processo de identificar erros de cálculo combinados (urgência + desconto) e orientar a IA a corrigir o comportamento esperado mantendo a integridade do restante do código.

    Evolução Incremental: Como solicitar novos recursos e refinamentos visuais sem quebrar o estado da aplicação.

📺 Assista ao Vídeo Completo

Confira o passo a passo da construção, o teste do bug ao vivo e a análise sobre o futuro da programação no YouTube:

▶️ [Assistir no canal Código Prático](https://youtu.be/BeZmOqY47-0)
👤 [Autor](https://nickolasbini.github.io/)

Desenvolvido por Nickolas Bini no canal Código Prático.

🏢 Agência: [Cervo Digital - Desenvolvimento de sistemas e automações sob medida](https://cervodigital.com.br)

📺 YouTube: [@CodigoPraticoOficial](https://www.youtube.com/@CodigoPraticoOficial)
