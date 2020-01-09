
**Anotações de aulas**

**Oracle Database 12c R2: Administration - Lesson 01/11 PT-BR** <br>
**Oracle Database 12c R2: Administration - Lesson 02/11 PT-BR** <br>
**Oracle Database 12c R2: Administration - Lesson 03/11 PT-BR** <br>
**Oracle Database 12c R2: Administration - Lesson 04/11 PT-BR** <br>
**Oracle Database 12c R2: Administration - Lesson 05/11 PT-BR** <br>

Ao criar o banco um lister padrão é criado chamado de **LISTENER**<br>
O **LISTERNER** é usado para criar conexões com o banco e subi os processos para o servidor <br>
Porta padrão do LITENER **1521**. Pode ser alterada<br>
O listener pode usar dois tipos de protocolo de comunicação: **TCP/IP** e **IPC** <br>

O listener pode ter um apelido padrão chamado **ORCL** <BR>

Quando criar um novo **LISTENER** ?  <br>
Quando houver demorar para abrir conexões com o banco <br>
Quando existir muitos eventos de espera <br>

Arquivos usados pelo listener: **listener.ora**, **tnsnames.ora** e **sqlnet.ora**<br>
**listener.ora**: Arquivo de configuração do **LISTERNER**: **PROTOCOLO**, **HOST**, **PORTA** E **PERMISSÃO** <br>
**tnsnames.ora**: Arquivo de configuração local de rede do banco <br>
**sqlnet.ora**: Arquivo que guarda o caminho de diretórios para conexões com o banco (**Usado apenas no Oracle 11g**)<br>

Um único LISTENER pode suportar conexão para até 9.000.000 Milhões de clientes. <br>

REGISTRAR UM BANCO NO LISTENER <br> 

O ORCLE usa um registro chamado **REGISTRO DINAMICO** para que o ORACLE ser reconhecendo pelo LISTENER. <br>

Exibir parâmetros da instancia de banco de dados: **show parameter instance** <br>
Exibir nome e o local onde estão os listener da base: **show parameter local_listener** <br> 
Exibir os serviços do listener: **show parameter servi** <br>
Exibir os remote listener: **show parameter remote_l** <br>

