# Configurando-Recursos-e-Dimensionamentos-em-M-quinas-Virtuais-na-Azure
Configurando Recursos e Dimensionamentos em Máquinas Virtuais na Azure
Após a criação da conta no portal da Azure: https://portal.azure.com, faça login com sua conta, vá em meu lateral: maquinas viturais +criar e em seguida escolha maquina virtual ou selecione uma VM já existente
clique em configurações para ajustar recursos
na configuração de recursos basicos, nome da VM : EXEMPLO TESTE
escolha o sistema operacional: windows ou linux
Tamanho: define CPU e memoria
região : escolha uma próxima para melhor desempenho e menor latência
o tamanho da VM define a sua capacidade de processamento e de memória que ficará disponível
Na configuração de disco, na aba discos, na ciração da VM ou depois em configurações: Discos
Tipos de disco: OS disk: disco do sistema operacional e data disk: discos adicionais para armazenamento de dados
após esolha o tipo: standard HDD: esse é o mais barato, desempenho basico, o standard SSD: bom desempenho e custo médio e o premium SSD: alta performance, recomendado para produção
Tamanho do disco: ajuste conforme necessidade
Em configurações de Rede, aba Rede: configure a VNet e sbu-rede, endereço IP: publico ou privado, portas de entrada: RDP quanto windows e SSH para Linux, segurança de rede: use NSGs para controlar acesso
Em dimensionamento vertical, aumentar CPU/RAM de uma VM existente: menu da VM: tamanho, escolha um tamanho maior clicando em redimensionar, limite: a VM precisa estar desligada para redimensionamento em alguns casos
Em dimensionamento horizontal, adicionar mais VMs para suportar carga, use conjuntos de escala, configure: numero inicial de instancias, regra de autoescalonamento (obs:  o azure pode criar ou remover VMs automaticamente conforme demanda).
Em configurar backup e monitoramento: Apure backup: criar recovery services vault, monitoramento: azure monitor: acompanhar CPU, memória, rede, Em alertas automaticos: configure notificações de sobrecarga ou falha
em Revisar e  aplicar: clique em revisar+criar, confirme configurações e clique em criar, aguarde provisionamento e teste a VM
