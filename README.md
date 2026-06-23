# 🚀 Amazon S3: Governança, Segurança e Gerenciamento

Laboratório focado em recursos avançados do Amazon S3 para governança e segurança. O projeto abrange criação de buckets seguros, versionamento, automação de ciclo de vida e URLs pré-assinadas para compartilhamento. Inclui também a implementação de auditoria técnica através da ativação de logs de acesso em bucket dedicado para controle operacional.

---

## 🏗️ Arquitetura do Laboratório
![Arquitetura S3](img/Captura%20de%20Tela%20(1962).png)

---

## 🛠️ Passo a Passo da Implementação

1. **Criação e Configuração de Buckets:**
   * Criação do bucket principal (`bucket-edn-priscillacorrea`) e de um bucket dedicado exclusivamente para o armazenamento de logs de acesso (`s3-access-logs-priscillacorrea`).

2. **Proteção de Dados (Versionamento):**
   * Ativação do versionamento no bucket para permitir a recuperação de diferentes estados de um arquivo após modificações.

3. **Gestão de Ciclo de Vida:**
   * Configuração de regras para mover objetos automaticamente para classes de armazenamento mais econômicas (transição para Glacier) após 30 dias, otimizando custos.

4. **Auditoria e Logs:**
   * Ativação do registro de logs de acesso ao servidor, garantindo uma trilha de auditoria completa das operações realizadas no bucket principal.

5. **Acesso Seguro:**
   * Geração de URLs pré-assinadas para disponibilizar objetos de forma temporária e segura.

---

## 📂 Evidências

## 📂 Evidências

* **Arquitetura:**
  ![Arquitetura S3](img/Captura%20de%20Tela%20(1962).png)

* **Buckets Criados:**
  ![Lista de Buckets](img/Captura%20de%20Tela%20(1968).png)

* **Versionamento Habilitado:**
  ![Status do Versionamento](img/Captura%20de%20Tela%20(1970).png)

* **Regra de Ciclo de Vida:**
  ![Regra MoverParaGlacier](img/Captura%20de%20Tela%20(1972).png)

* **Logs de Acesso Gerados:**
  ![Logs de Auditoria](img/Captura%20de%20Tela%20(1974).png)

* **Arquivo com Versões:**
  ![Arquivo no Bucket](img/Captura%20de%20Tela%20(1979).png)

---

**Priscilla Correa 💙**