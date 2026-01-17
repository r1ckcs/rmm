# HMM - Heimdall Monitoring & Manager 🌐🦉

Este repositório contém a documentação técnica e as diretrizes de configuração para o assistente de IA especializado na plataforma **HMM**, desenvolvido como parte do **Desafio Fase 1 - Criando um assistente especializado de IA**.

## 📋 Sobre o Projeto
O **HMM (Heimdall Monitoring & Manager)** é uma solução de infraestrutura que integra automação **SD-WAN** com a tecnologia de **Digital Twin** (Gêmeo Digital). O objetivo deste projeto foi projetar e configurar um assistente de IA que atue como um especialista técnico confiável, utilizando o Google NotebookLM como motor de processamento.

## 🤖 O Assistente Especializado
O assistente foi configurado para refletir rigorosamente os traços de caráter exigidos pelas diretrizes do desafio:
* **Especialista:** Atua como autoridade máxima sobre o produto, com comunicação formal e técnica de nível sênior.
* **Comunicador:** Além de responder dúvidas, utiliza exemplos práticos da documentação para ensinar o funcionamento do sistema.
* **Integridade:** Responde exclusivamente com base nos documentos fornecidos, evitando qualquer tipo de especulação ou opinião.
* **Transparência:** Reconhece limitações de conhecimento e direciona o usuário para o canal de suporte oficial (`suport@hmm.com`) quando necessário.

## 🧠 Engenharia de Prompt Aplicada
Para garantir a precisão e confiabilidade das respostas, foram aplicadas as seguintes técnicas:
1. **Chain of Thought (Cadeia de Pensamento):** O assistente segue um processo lógico interno de verificação de escopo e evidência antes de gerar cada resposta.
2. **Few-Shot (Aprendizado com Exemplos):** Foram fornecidos exemplos de interações técnicas, comparativas e fora de escopo para calibrar o tom e a precisão do agente.

## 📂 Estrutura de Entrega
Conforme os requisitos obrigatórios, este repositório disponibiliza:
* `Produto_HMM.pdf`: Documento com o escopo estruturado do produto (SD-WAN e Digital Twin).
* `Prompt_Especialista.md`: Documento contendo o prompt detalhado e as técnicas aplicadas.

## 🔗 Acesso ao Assistente (NotebookLM)
O assistente está público e pode ser testado através do link abaixo:

👉 **https://notebooklm.google.com/notebook/aa5ebffc-7b4c-43c9-87ab-7dcb1a7c662f?authuser=1**

> **Importante:** Para a avaliação, o link está configurado como "Qualquer pessoa com o link" e com a opção "Todo o notebook" habilitada para visualização das fontes.

---
**Desenvolvido por Henrique Souza**
[cite_start]*Projeto integrante do desafio de criação de assistentes de IA da Rocketseat.* [cite: 1, 150]
