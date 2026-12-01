# 🛡️ Colaborador Pro

O **Colaborador Pro** é um aplicativo web responsivo (PWA) desenvolvido para gestão assistencial, controle de turnos, registro de ponto, acompanhamento clínico e diário de bordo para equipes de cuidadoras e familiares.

---

## 📋 Sobre o Projeto

Nascido de uma necessidade real do cotidiano, o **Colaborador Pro** substitui anotações manuais em cadernos e lançamentos dispersos por uma plataforma centralizada, ágil e acessível diretamente pelo navegador do smartphone.

### 🎯 Objetivos e Funcionalidades Entregues
- **Registro de Ponto e Turnos:** Marcação simplificada de entrada e saída com cálculo automático de duração, regras flexíveis de remuneração (`Hora`, `Fixo_Plantao` ou `Sem_Valor`) e painel financeiro de baixas e pagamentos.
- **Diário Assistencial Integrado (3 Módulos Clínicos):**
  - **💊 Remédios:** Atalhos rápidos para medicações cadastradas e histórico cronológico de administração.
  - **🍽️ Nutrição:** Registro de refeições, descrição alimentar e nível de aceitação.
  - **🩺 Saúde Diária:** Acompanhamento de pressão arterial (sistólica/diastólica), temperatura, glicemia, eliminações fisiológicas e notas clínicas.
- **Segurança e Privacidade (Controle de Acesso por Perfis):** Autenticação via PIN individual com segregação dinâmica de interface — o perfil **Gestor** administra toda a equipe e o módulo financeiro, enquanto o perfil **Colaborador** visualiza apenas seus próprios plantões e colabora nos registros assistenciais compartilhados.
- **Multiplataforma:** Interface responsiva otimizada para smartphones, tablets e computadores.

### Idealização e Parceria de Desenvolvimento
Este projeto é fruto da **idealização, arquitetura funcional e visão de produto de Claudio**, desenvolvido em parceria técnica com a **Inteligência Artificial (Gemini)**, que atuou na engenharia de software, estruturação do backend e codificação da interface.

---

## 🛠️ Arquitetura Técnica

O sistema opera sob uma arquitetura *serverless* leve, resiliente e de custo zero de hospedagem, integrando o ecossistema Google a uma interface web progressiva:

```text
+-----------------------------------+
|      Frontend (PWA / Mobile)      |
|   HTML5 + CSS3 + Vanilla JS       |
|   Hospedado via GitHub Pages      |
+-----------------+-----------------+
                  |
                  | HTTPS / JSON (Fetch API)
                  v
+-----------------------------------+
|     Backend & Regras de Negócio   |
|       Google Apps Script          |
|   Autenticação PIN & LockService  |
+-----------------+-----------------+
                  |
                  | Leitura / Escrita Estruturada
                  v
+-----------------------------------+
|       Banco de Dados Relacional   |
|          Google Sheets            |
|  (DB_Gestao_Colaborador_Pro_app)  |
+-----------------------------------+
