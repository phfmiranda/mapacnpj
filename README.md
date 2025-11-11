# Mapa CNPJ - Consulta e API

Uma ferramenta completa para consulta e cadastro de empresas através do CNPJ, com interface web e API RESTful.

## 📋 Sobre o Projeto

Este projeto oferece uma solução para consulta de dados de empresas brasileiras através do CNPJ, permitindo tanto o uso via interface web quanto integração direta via API.

## ✨ Funcionalidades

- 🔍 **Consulta de CNPJ** via interface web
- 💾 **Cadastro local** de empresas consultadas
- 🔌 **API RESTful** para integração direta
- 📊 **Dados completos** incluindo:
  - Dados cadastrais da empresa
  - Endereço completo
  - CNAEs principal e secundários
  - Situação cadastral
  - Informações do Simples Nacional
  - Quadro societário
  - Inscrições estaduais

## 🚀 Como Usar

### Interface Web

1. Acesse a interface web
2. Digite o CNPJ no formato `00.000.000/0000-00`
3. Clique em "Consultar dados"
4. Os dados serão exibidos e cadastrados localmente

### API REST

**Endpoint:** `https://mapacnpj.seunegocionanuvem.com.br/api/{CNPJ_APENAS_DIGITOS}`
