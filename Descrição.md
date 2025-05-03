
**Vídeo de Apresentação**  
*(pendente)*  

## Tema do Sistema  
O **PetAgenda** é um sistema de agendamento de serviços para petshops, voltado para donos de animais e estabelecimentos veterinários. Ele foi criado para resolver o problema comum de desorganização no agendamento de banho, tosa e consultas, que hoje é feito manualmente ou por planilhas. O **PetAgenda** surge como uma ferramenta essencial para automatizar esses processos, reduzir falhas humanas e melhorar a experiência dos clientes.
  
Este tema foi selecionado por abordar um desafio recorrente no setor de serviços, em geral: a gestão ineficiente de agendamentos.

## Descrição do Sistema  
O **PetAgenda** oferece funcionalidades para **dois tipos de usuários**:  

### **Para o Dono do Petshop (Admin):**  
- Cadastrar serviços (ex: "Banho Premium", "Consulta Veterinária") com preços e durações.  
- Gerenciar horários disponíveis por funcionário.  
- Visualizar relatórios de agendamentos diários/semanais.  
- Registrar a conclusão de serviços.  

### **Para os Clientes:**  
- Agendar serviços de forma intuitiva, escolhendo data/horário.  
- Visualizar histórico de atendimentos do seu pet.  
- Upload de foto do animal para identificação rápida.  

**Diferenciais:**  
- Verificação em tempo real de horários disponíveis via **AJAX**.  
- Notificações por e-mail (opcional, se o professor permitir extensões).  

## Impacto Esperado  
Com o **PetAgenda**, espera-se:  
- **Redução** nos conflitos de agendamento.  
- **Aumento na satisfação** dos clientes pela autonomia e transparência.  
- **Economia de tempo** para funcionários, que poderão focar em atendimentos.  

## Requisitos Técnicos  
O desenvolvimento utilizará:  
- **Back-end**: PHP (Orientado a Objetos) + MVC (mini-framework da disciplina).  
- **Banco de Dados**: MySQL (Docker).  
- **Front-end**: HTML/CSS (Bootstrap opcional).  
- **Testes**: PHPUnit (testes unitários) + Codeception (testes de aceitação).  
- **Gerenciamento**: GitHub Projects.  
- **Deploy**: Docker Compose.  