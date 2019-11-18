
**Rabiscos de aulas e artigos**

-- Erro ORA-01034: ORACLE not available ORA-27101: shared memory realm does not exist <br>

-- Solução: <br>

-- Logar em uma instacia inativa <br>
sqlplus / as sysdba; <br>

-- Criar o caminho do pfile <br>
create spfile from pfile='F:\oracle\admin\curso\pfile\init.ora'; <br>

-- Reiniciar o banco <br>
startup force; <br>

-- Deslogar e logar com sqlplus sys/123 as sysdba; <br>