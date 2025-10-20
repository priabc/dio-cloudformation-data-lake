## 🚀 Projeto DIO - Data Lake Automatizado com AWS CloudFormation

## 📘 Descrição
Este repositório foi desenvolvido como parte do desafio **“Automatizando com AWS CloudFormation”** da DIO.  
O objetivo é implementar uma **infraestrutura automatizada de Data Lake** na AWS utilizando **Infraestrutura como Código (IaC)**, aplicando boas práticas de automação, versionamento e segurança.

---

## 🧠 Objetivos de Aprendizagem
- Aplicar conceitos de **CloudFormation** em um caso real.  
- Criar recursos AWS via código (IaC).  
- Entender a arquitetura de um **Data Lake básico**.  
- Documentar processos técnicos e usar o **GitHub como portfólio profissional**.

---

## 🧩 Arquitetura da Solução
O projeto cria automaticamente:

- **S3 Bucket (Raw Data)** → Armazena dados brutos (não tratados)  
- **S3 Bucket (Processed Data)** → Armazena dados tratados ou prontos para análise  
- **Criptografia AES256** → Garante segurança dos dados armazenados  
- **Controle de Versões** → Mantém histórico de arquivos enviados  
- **IAM Permissões Automáticas** (padrão da conta AWS)
