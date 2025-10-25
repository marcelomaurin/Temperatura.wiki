
# A quem destina este projeto
O Projeto Temperatura foi criado de forma livre, onde auxilia empresas de pequeno porte, ou unidades de saúde publica que precisam controlar a temperatura de equipamentos, tais como geladeiras de medicamentos e armazenamento de medicamentos.

# Depende de equipamentos?
Sim, o projeto é um conjunto de software e hardware todos abertos.
Permitindo que Tecnólogos em Sistemas Biomédicos ou Makers construam o equipamento e de fato usem a arquitetura de forma aberta.

# O projeto é de graça?
Sim, não existe licença de uso para o software ou para o hardware, todos os módulos são gratuitos, ficando livre para o uso. 
Porem é proibido a comercialização tanto das partes como dos equipamentos, bem como a customização de seu software.

O uso pessoal para pessoa física e jurídica é autorizado desde que não seja modificado nenhuma das partes.

O único custo que será cobrado é se houver necessidade de customização, ai peço que entrem em contato para que faça o orçamento.

# Como funciona 
Existem 3 tipos de equipamento
- Sensor com conexão USB
- Sensor com rede de cabo RJ45
- Sensor por wifi

Cada equipamento possui características especificas.


O Software srvTemp gerencia todos os equipamentos na rede, coletando as informações de temperatura e por fim gerando relatórios com temperatura máxima, mínima e atual. 

O srvTemp funciona exclusivamente no windows. 

# Armazenamento de dados
O srvTemp armazena os dados coletados em um banco de dados Sql lite. O monitoramento e armazenamento é feito de 10 em 10 segundos, sendo registrado apenas quando houver mudança.

# Alarme de ocorrências.
O srvTemp permite o uso integrado do projeto SMS , de minha própria autoria para disparo de SMS caso a temperatura critica seja alcançada.








