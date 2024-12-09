_# Documentação de Implementação do Projeto CorpInfo

## **Informações Gerais**

### **Curso**: Técnico em Desenvolvimento de Sistemas – SENAI Dendezeiros  
### **Autores**:  
- Matheus Nogueira Lima de Souza  
- Cleiton Muniz da Cruz  
- Agnelo de Santana Neto  
- Rafael Silva de Oliveira  
- Gabriel Ricardo do Carmo Santos  
- Diane Marli Souza Santos  

### **Orientador**: Prof. Carlos Anderson Santos de Jesus  
### **Local e Data**: Salvador, 2024  

---

## **Resumo**

O **CorpInfo** é um aplicativo corporativo híbrido desenvolvido com o objetivo de otimizar a comunicação interna em empresas. Através do uso de frameworks como Apache Cordova e tecnologias como Firebase, o sistema oferece funcionalidades como mensagens diretas, agenda de tarefas e notificações, garantindo eficiência e segurança.  
Os métodos utilizados foram exploratórios e descritivos, baseados em desenvolvimento prático, consulta a bibliografias e vídeos tutoriais. Embora o aplicativo tenha apresentado algumas limitações, como no recurso de chat, ele demonstrou potencial para melhorar o ambiente corporativo e atender às necessidades de comunicação.

---

## **Sumário**

1. **Introdução**  
2. **Desenvolvimento**  
   - 2.1 Concepção da Ideia  
   - 2.2 Desenvolvimento do Aplicativo  
   - 2.3 Plano de Implementação  
      - 2.3.1 Infraestrutura  
      - 2.3.2 Requisitos do Aplicativo  
      - 2.3.3 Autenticação  
      - 2.3.4 Notificações  
      - 2.3.5 Serviço de Backup  
   - 2.4 Integração com o RH  
      - 2.4.1 Funcionamento Independente  
      - 2.4.2 Migração de Dados  
      - 2.4.3 Integração em Massa  
   - 2.5 Parametrização do Sistema  
      - 2.5.1 Configurações de Personalização para o Usuário  
      - 2.5.2 Configurações para o Funcionamento Inicial da Empresa  
   - 2.6 Funcionalidades Básicas  
   - 2.7 Personalização  
   - 2.8 Metas SMART  
      - 2.8.1 Meta de Funcionalidade  
      - 2.8.2 Meta de Desempenho  
3. **Conclusão**  

---

## **1. Introdução**

O **CorpInfo** é uma solução criada para solucionar problemas de comunicação no ambiente corporativo, respeitando a privacidade dos colaboradores. Com funcionalidades como tela de avisos, mensagens diretas e agenda de tarefas, o aplicativo separa o pessoal do profissional, promovendo um ambiente mais organizado e produtivo.

---

## **2. Desenvolvimento**

### **2.1 Concepção da Ideia**

A ideia do **CorpInfo** surgiu a partir da necessidade de criar uma comunicação mais profissional e menos invasiva dentro das empresas. Foi realizada uma análise de mercado, que evidenciou a ausência de ferramentas voltadas exclusivamente para comunicação corporativa.  

Após validar a proposta com potenciais usuários usando o Maze, decidimos focar em funcionalidades essenciais: **chat interno** e **agenda de tarefas**.  

---

### **2.2 Desenvolvimento do Aplicativo**

- **Framework Utilizado**: Apache Cordova (aplicativo híbrido).  
- **Front-end**: HTML, CSS, JavaScript.  
- **Back-end**: Firebase (autenticação, banco de dados em tempo real e notificações).  
- **Ferramentas Auxiliares**: GitHub, Codespaces e Trello.  
- **Segurança**: Implementação de criptografia para proteger dados sensíveis.  

#### **Funcionalidades Desenvolvidas**  
- Tela de avisos.  
- Sistema de mensagens diretas.  
- Agenda de tarefas.  

---

### **2.3 Plano de Implementação**

#### **2.3.1 Infraestrutura**  
- Servidor central para gerenciamento.  
- Banco de dados Firebase.  
- Serviços de hospedagem.  

#### **2.3.2 Requisitos do Aplicativo**  
- Processador: Mínimo 1 GHz.  
- RAM: 2 GB.  
- Armazenamento: 100 MB.  
- Sistema: Android 6.0 ou superior.  
- Conexão com internet.  

#### **2.3.3 Autenticação**  
Implementação de autenticação para proteger o acesso e os dados corporativos.

#### **2.3.4 Notificações**  
Sistema integrado para informar os usuários sobre atualizações e atividades.

#### **2.3.5 Serviço de Backup**  
Backups regulares para proteção e recuperação de dados.

---

### **2.4 Integração com o RH**

#### **2.4.1 Funcionamento Independente**  
Cadastro simplificado de usuários sem necessidade de integração direta com o banco de dados do RH.

#### **2.4.2 Migração de Dados**  
Permite importar informações básicas de funcionários (ex.: nome, função) via planilhas.

#### **2.4.3 Integração em Massa**  
Suporte para grandes volumes de dados utilizando ferramentas de migração.

---

### **2.5 Parametrização do Sistema**

#### **2.5.1 Configurações de Personalização para o Usuário**  
- Alteração de senha.  
- Interface responsiva para diferentes dispositivos.  

#### **2.5.2 Configurações para o Funcionamento Inicial da Empresa**  
- Personalização de logotipo e nome.  
- Cadastro de administradores.  
- Gerenciamento de funcionários e informações.  

---

### **2.6 Funcionalidades Básicas**

- Comunicação via mensagens de texto.  
- Grupos para compartilhamento de informações.  
- Notificações automáticas.  
- Suporte para anexos.  

---

### **2.7 Personalização**

O sistema é totalmente responsivo, adaptando-se a dispositivos móveis e desktops.

---

### **2.8 Metas SMART**

#### **2.8.1 Meta de Funcionalidade**  
- Testar 100% das funcionalidades em até duas semanas.  

#### **2.8.2 Meta de Desempenho**  
- Reduzir o tempo de resposta para menos de 2 segundos em 90% das interações.

---

## **3. Conclusão**

O desenvolvimento do **CorpInfo** trouxe soluções práticas para a comunicação interna de empresas. Com o uso de tecnologias modernas e validação com usuários, o aplicativo oferece funcionalidades intuitivas que atendem às necessidades corporativas. O projeto destaca-se pela inovação e o potencial de evolução contínua.  _