<p align="center">
  <img src="logo.jpeg" width="100%">
</p>

# 🛡️ Laboratório de Backup, Restore e Recovery — Oracle Database 21c XE

Laboratório prático focado na validação de estratégias de backup físico e recuperação de desastres no **Oracle Database 21c Express Edition** utilizando **RMAN (Recovery Manager)** e **SQL*Plus**.

## 🎯 Objetivo
Testar a recuperabilidade e a consistência transacional (via SCN e *Archived Redo Logs*) de um ambiente Oracle Multitenant após uma falha crítica nos *datafiles*, garantindo a restauração integral dos *schemas* e dos registros gravados antes e depois de um backup *online*.

## ⚙️ Ambiente e Configurações
* **SGBD:** Oracle Database 21c Express Edition (v21.3) — Windows 11
* **Arquitetura:** Multitenant — CDB `XE` (`CDB$ROOT`, `PDB$SEED` e PDB `XEPDB1`)
* **Parâmetros Principais:**
  * Modo `ARCHIVELOG` ativo
  * `CONTROLFILE AUTOBACKUP ON`
  * Política de retenção configurada com redundância `1`
  * Destino de backup em disco configurado via RMAN

## 🧪 Etapas do Laboratório
1. **Mapeamento do Ambiente:** Inspeção de *control files*, *data files*, *online/archived redo logs*, SCN e configurações do RMAN (`SHOW ALL`).
2. **Backup e Continuidade Transacional:** Criação da tabela de teste (`TESTE_RMAN_LAB_BACKUP_RECOVERY`), inserção de registro pré-backup, execução do backup completo, inserção de registro pós-backup, arquivamento forçado (`ALTER SYSTEM ARCHIVE LOG CURRENT`) e backup dos *archives*.
3. **Simulação de Falha:** Movimentação física dos *datafiles* ativos, bloqueando a abertura da instância e o acesso ao `XEPDB1`.
4. **Restore & Recovery:** Inicialização em modo `MOUNT`, restauração dos arquivos (`RESTORE DATABASE`), aplicação dos *redo logs* arquivados (`RECOVER DATABASE`) e reabertura do banco (`ALTER DATABASE OPEN`).

## ✅ Resultados
* Banco de dados e PDB `XEPDB1` reabertos em modo `READ WRITE`.
* Restauração completa dos *schemas* de usuário e de todos os registros inseridos antes e após a execução do backup.

---
**Autor:** João Pedro da Silva Faria — Tecnologia em Banco de Dados (FATEC Bauru/SP)  
**LinkedIn:** [linkedin.com/in/joão-pedro-faria](www.linkedin.com/in/joaop-faria)