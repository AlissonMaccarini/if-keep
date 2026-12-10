# IFkeep 📝

O **IFkeep** é uma aplicação web full-stack desenvolvida para a gestão eficiente de notas de estudo, organização por matérias e retenção automática de itens arquivados.

---

## 🚀 Acessar a Aplicação (Produção)
- **Frontend (Aplicação Web):** https://ifkeep-frontend.onrender.com
- **Backend (API Server):** https://ifkeep-backend.onrender.com

---

## 🛠️ Tecnologias Utilizadas

### **Frontend**
- **React** (Create React App)
- **TypeScript**
- **Styled Components**
- **Axios** para consumo de APIs

### **Backend**
- **Node.js** & **Express**
- **MySQL** (hospedado na nuvem via **TiDB Cloud** com conexão SSL)
- **JSON Web Token (JWT)** para autenticação de sessões
- **Bcrypt** para hash e criptografia de senhas

---

## ✨ Funcionalidades Principais
- **Autenticação Segura:** Cadastro de usuários, login com hash de senha (`bcrypt`) e recuperação de acesso por palavra-secreta.
- **Gestão de Matérias:** Criação, edição/renomeação e exclusão de disciplinas escolares com atualização vinculada às notas.
- **Blocos de Notas Avançados:** Criação de notas com título e conteúdo, fixação (*pinned*) e personalização de cores.
- **Arquivo Automático:** Notas arquivadas ficam em retenção por até 10 dias e são removidas automaticamente após esse prazo por rotina no servidor.

---

## 📁 Documentação e Diagramas
Os diagramas do projeto estão disponíveis na pasta `DOCS/`:
- Diagrama de Casos de Uso
- Diagrama de Sequência
- Diagrama de Classes
- Diagrama de Objetos
- Modelo / Diagrama de Banco de Dados (DER)

*(Confira os arquivos diretamente em `DOCS/` no repositório.)*

---

## ⚙️ Como Executar o Projeto Localmente

### 1. Clonar o Repositório
```bash
git clone [https://github.com/AlissonMaccarini/if-keep.git](https://github.com/AlissonMaccarini/if-keep.git)
cd if-keep
