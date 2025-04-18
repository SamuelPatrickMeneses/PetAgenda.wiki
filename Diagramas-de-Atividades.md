## Vídeo explicativo (pendente)

### Agendamento de Serviços  
![DiagramaAgendamento](https://github.com/user-attachments/assets/DiagramaAgendamento.png)  
*(Clique na imagem para ampliar)*  

Fluxo completo desde o login até a confirmação do agendamento, incluindo:  
- Seleção obrigatória de pet cadastrado  
- Verificação em tempo real de horários via AJAX  
- Notificação automática ao administrador  

### Upload de Fotos  
![DiagramaUpload](https://github.com/user-attachments/assets/DiagramaUpload.png)  
Validações críticas:  
- Formato (apenas JPG/PNG)  
- Tamanho máximo (2MB)  
- Vinculação automática ao pet selecionado  

### Gestão Administrativa  
![DiagramaAdmin](https://github.com/user-attachments/assets/DiagramaAdmin.png)  
Inclui:  
- Aprovação/cancelamento de agendamentos  
- Relatórios de serviços mais solicitados  
- Cadastro de novos serviços  

### Tratamento de Erros  
![DiagramaErros](https://github.com/user-attachments/assets/DiagramaErros.png)  
Cenários cobertos:  
- Tentativa de agendamento sem pet cadastrado  
- Conflitos de horário  
- Falhas no upload de imagens  