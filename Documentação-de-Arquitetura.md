## Introdução

### Finalidade

Este documento oferece uma visão geral arquitetural abrangente do sistema. O objetivo deste documento é capturar e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao sistema.

### Escopo

O documento se aplica a um sistema de uma fechadura automática via dispositivos móveis.

### Representação de Arquitetura

Esse documento apresenta a arquitetura em forma de caso de uso.

### Objetivos de Arquitetura e Restrições

O aplicativo é desenvolvido para dispositivos móveis com sistema android 4.0+, em dispositivos com sistemas inferiores não será possível a execução do aplicativo.

### Visualização da Arquitetura


![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/diagrama.png)

### Descrição:
A pessoa física irá pressionar o botão, que enviará uma notificação para o dispositivo mobile via nuvem, e o usuário irá abrir ou não a fechadura, ao selecionar a opção desejada a decisão voltará para a ESP88266-12e via nuvem.

