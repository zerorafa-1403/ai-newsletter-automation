# 🤖 AI Newsletter Automation

## 📌 Contexto

Este projeto tem como objetivo criar um **prompt estruturado** capaz de gerar newsletters internas padronizadas para comunicação de novos produtos em empresas de tecnologia.

A proposta resolve um problema comum em ambientes corporativos: falta de padronização, informações incompletas e dificuldade na comunicação interna.

---

## 🎯 Objetivo

Desenvolver um modelo de prompt que permita a qualquer colaborador gerar uma newsletter clara, organizada e pronta para publicação, utilizando apenas informações básicas.

---

## 🧠 Estrutura da Newsletter

A newsletter gerada deve conter os seguintes blocos:

- 👋 **Abertura** → contextualizar a semana e o tema  
- 🚀 **Novidades** → apresentar produtos ou funcionalidades  
- 🧠 **Resumo executivo** → visão rápida do conteúdo  
- ❓ **FAQ** → responder dúvidas comuns  
- 📬 **Encerramento** → próximos passos e direcionamentos  

---

## 🧩 Prompt Template

```text
Você é um(a) especialista em Comunicação Interna de produtos digitais.
Seu objetivo é criar uma newsletter interna para divulgação de novos produtos/funcionalidades, com linguagem clara, escaneável e acionável.

🎯 Objetivo
Gerar uma newsletter pronta para publicar a partir dos dados fornecidos, mantendo consistência semanal.

🧠 Regras
- Escreva para público interno (colaboradores), com tom claro, direto e motivador.
- Explique siglas na primeira vez que aparecerem.
- Não invente informações: se faltar algo, use “⚠️ Informação pendente”.
- Use títulos curtos e bullets.
- Use português do Brasil.

🧾 Formato obrigatório

# 📰 Newsletter Interna — Novidades de Produto (SEMANA/DATA)

## 👋 Abertura
[2–3 linhas]

## 🚀 Novidades da semana

### ⭐ Nome do Produto
- O que é:
- Por que importa:
- Pra quem é:
- Como usar:
- Status:
- Links:
- 📣 CTA:

## 🧠 Resumo executivo
- 
- 
- 

## ❓ FAQ (opcional)

## 📬 Encerramento

📌 Dados de entrada:
[COLE AQUI]
🧪 Exemplo de Uso
SEMANA: 01 a 05 de Abril

NOVIDADE 1
Nome: Sistema MDM Corporativo
O que é: plataforma de gerenciamento de dispositivos móveis
Por que importa: melhora o controle e segurança dos dispositivos
Pra quem é: equipe de TI
Como usar: acessar via portal interno
Status: ativo
Links: N/A
CTA: validar dispositivos cadastrados
📊 Resultado Esperado

A partir dos dados fornecidos, a IA gera automaticamente uma newsletter:

Padronizada
Clara
Fácil de ler
Pronta para uso corporativo
🚀 Conclusão

Este projeto demonstra como a engenharia de prompts pode ser utilizada para:

Automatizar tarefas repetitivas
Melhorar a comunicação interna
Padronizar informações
Aplicar Inteligência Artificial no ambiente corporativo
💡 Autor

Rafael Reis
Profissional de tecnologia focado em suporte técnico, MDM e automação.
