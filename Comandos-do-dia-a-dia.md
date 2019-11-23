**Comandos do dia a dia**

Obs:<br>

- As palavras entre colchetes devem ser substituídas pelas informações do seu sistema.<br>
- Os colchetes não fazem parte do código.<br>
- Os -- (Os traços iniciais não fazem parte do código)<br>


Sempre desligar o banco ao sair do lab e monta-lo ao retora<br>
- Setar o ORACLE_SID = curso para o banco curso em seguida ligar o banco com o comando startup<br>
- Setar o ORACLE_SID = cursosql para o bancosql em seguida ligar o banco com o comando startup<br>

**Setar o CID de uma instâcia.**<br>
  -- set ORACLE_SID=[Nome do banco]

**Logar no banco com sysdba**<br>
  -- sqlplus sys/123 as sysdba

**Desligar e ligar o Banco**<br>

   - Desligar imediatamente<br>
   -- shutdown immediate

   - Abortar desligamento<br>
   -- shutdown abort

   - Ligar o banco<br>
   -- startup 

   - Forçar ligamento<br>
   -- startup force

   - Ligar o banco sem monta-lo<br>
   -- startup nomount

   - Ligar o banco e monta-lo<br>
   -- startup mount;

   - Ligar o banco apontado para um caminho especifico<br>
   -- startup [F]:\Caminho\caminho\caminho\caminho\[arquivo .ora]<br>
      exemplo: <br>
      -- startup pfile=F:\oracle\admin\curso\pfile\onit.ora

    - Logar em uma instacia inativa 
    -- sqplus / as sysdba;

**Informações do arquive log**<br>
  
   - Exibir infomações do archive log<br>
   -- archive log list;<br>
      ou<br>
   -- SELECT log_mode from v$database;<br>

   - Ativar archive log no banco<br>
   -- alter database archivelog<br>

   - Verificar se o serviço de archive log foi iniciado<br>
   -- SELECT archiver<br>
   -- FROM v$instance;<br>
   
   - Abrir o banco após ativar archive log<br>
   -- alter database open;
   
   - Exibir informações sobre grupos e membros de archive log<br>
   -- SELECT group#, sequence#, bytes, members, status<br>
   -- FROM v$log;<br>
   
   - Exibir informação do caminho onde está os arquivos de archive log<br>
   -- select * from v$logfile;<br>


**Exibir infomações do banco**<br>
   -- SELECT * FROM v$database;

**Exibir o nome do banco de dados a qual você está logado.**<br>
   -- SELECT name from v$database;

**Manipunando arquivos controlfiles e spfiles do banco**<br>

   - Exibir arquivo controlfile<br>
   -- select * from v$controlfile<br>
  
   - Exibir parametros do spfile<br>
   -- show parameter spfile<br>
   
   - Parametros do open_cursors<br>
   -- show parameter open_cursors<br>

**Trabalhando com datafiles**

**Gerenciando Usuários**

- Criando [usuario] <br>
-- CREATE USER [aluno] <br>
-- IDENTIFIED BY [aluno] -- Senha <br>
-- DEFAULT TABLESPACE [users] <br>
-- TEMPORARY TABLESPACE [temp]  -- Espaço de trabalho padrão <br>
-- QUOTA 1m ON [users] <br>
-- PASSWORD [EXPIRE]; -- Senha expira <br>

- Exibir todos os usuários do Banco <br>
-- SELECT * FROM [dba_users]; <br>

- Bloquear usuário; <br>
-- ALTER USER [aluno] account lock; <br>

- Desbloquear usuário; <br>
-- ALTER USER [aluno] account unlock; <br>

- Alterar a senha de um usuário <br>
-- ALTER USER [aluno] IDENTIFIED BY aluno; <br>

- Excluir usuário <br>
-- DROP USER [aluno]; <br>

**Gerenciando Privilégios**

**Backup**

- Escrever os arquivos em disco antes de realizar o Backup. <br>
-- ALTER SYSTEM SWITCH LOGFILE;

- Colocar a tablespace em modo de Backup. <br>
-- ALTER TABLESPACE [Nome da tbs] BEGIN BACKUP;

- Tirar a tablespace do modo backup.<br>
-- Alter TABLESPACE TBS_CURSO end backup; 

- Colocar o Banco inteiro em modo de Backup. <br>
-- ALTER DATABASE BEGIN BACKUP;

- Tirar o Banco inteiro do modo Backup. <br>
-- ALTER DATABASE BEGIN BACKUP;

- Verificar se banco esta em modo Backup. <br>
- É necessário saber o número do datafile. <br>
- Será exibido ATIVO a direita do datafile. <br>
-- SELECT * FROM V$BACKUP; <br>

**Recovery**









   

