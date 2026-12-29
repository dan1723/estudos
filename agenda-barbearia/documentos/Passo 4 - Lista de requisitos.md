# Lista de requisitos

## Requisitos funcionais

| Código | Quem | O que o sistema permite ou faz | Pergunta |
|---|---|---|---|
| RF01 | cliente | Marcar um horário pelo celular | 1 |
| RF02 | cliente | Desmarcar o próprio horário | 3 |
| RF03 | sistema | avisar o barbeiro quando alguém marcar ou desmarcar | 20 |
| RF04 | barbeiro | Fechar um pedaço do dia, para ninguém marcar | 6 | 
| RF05 | sistema | avisar o barbeiro quando o cliente atingir 3 faltas | 5 |
| RF06 | barbeiro | Decidir bloquear o cliente | 5 |
| RF07 | sistema | mostrar o cartão fidelidade | 16 |
| RF08 | sistema | lembrar o cliente do seu corte | 20 |
| RF09 | cliente | trocar de horário | 3 |
| RF10 | barbeiro | deixar uma parte do dia separado para os clientes cortarem por ordem de chegada | 12 |  
| RF11 | barbeiro | desbloquear o cliente faltoso | 5 | 


## Regras de negócio

| Código | Regra | Pergunta |
|---|---|---|
| RN01 | Desmarcar com menos de 2 horas conta como "em cima da hora" | 4 |
| RN02 | Depois de cada serviço, a agenda reserva 10 minutos para a limpeza | 8 |
| RN03 | O último serviço precisa terminar até a hora de fechar ou da pausa. A limpeza é feita depois | 11 |
| RN04 | 3 faltas são o limite, o barbeiro decide se bloqueia, e o cliente não pode saber que foi bloqueado | 5 |
| RN05 | O cliente vê somente os próprios horários e os horários livres. Nunca vê o nome, o telefone ou o horário de outro cliente | 13 | 
| RN06 | 10 cortes dão um brinde para o cliente, porém não deve ser contado falta ou desistência | 16 | 
| RN07 | Nos dias de sexta das 08h30 às 10h00 ninguem marca pelo aplicativo e nos dias de sábado das 08h00 às 09h30 também | 18 |


## Requisitos não-funcionais

| Código | Requisito | Pergunta |
|---|---|---|
| RNF01 | No 4G, a tela inicial abre em até 5 segundos (a confirmar) | 14 |
| RNF02 | O aplicativo precisar funcionar em aparelhos celulares e os botões precisam ter 44px | 14 |
| RNF03 | Custa no máximo R$ 50 por mês, sem taxa extra, e pode ser cancelado quando ele quiser | 15 |
| RNF04 | O barbeiro continua conectado no celular dele, sem digitar a senha toda vez que abrir | 13 | 


## Em aberto
- Desmarcar em cima da hora soma no limite de 3 faltas, ou não?
- Qual brinde ele prentende dar para os seus clientes?
- Quando ele pretende contratar um ajudante? 
- Como proteger os telefones dos clientes, se alguém pegar o celular dele.
- Qual mensagem deve aparecer para o cliente que for bloqueado.
- A regra das 2 horas vale para o sábado também? 