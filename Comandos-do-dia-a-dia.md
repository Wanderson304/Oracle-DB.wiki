**Comandos do dia a dia**

-- Iniciar em uma instacia.<br>
set ORACLE_CID=[Nome do banco]

-- Logar no banco com sysdba<br>
sqlplus sys/123 as sysdba

-- Gesligar o banco imediantamente<br>
shutdown immediate

-- Ligar o banco<br>
startup 

-- Exibir informações do arquive log<br>
archive log list;

ou 

SELECT log_mode from v$database;

-- Exibir infomações do banco.<br>
SELECT * FROM v$database;

-- Exibir o nome do banco de dados a qual <br>
   você está logado.
SELECT name from v$database;

-- 
