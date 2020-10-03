# Especificação de caso de uso

## 1. Cadastrar-se na Plataforma como Contratante

| Objetivo: | Este caso de uso tem como finalidade possibilitar o cadastro dos clientes da plataforma. |
| --------- | :-: |
| Requisitos: | Qualquer um pode se cadastrar |
| Atores: | Contratante |
| Pré-condições: | Estar na página inicial da plataforma |
| Fluxo principal: | 1. Selecionar a opção de cadastrar-se como Contratante. <br><br> 2. Preencher o formulário com e-mail, nome, nome de usuário, senha, confirmação de senha, idade e telefone assim como a confirmação de que aceita as Políticas de Uso. <br><br> 3. Confirmar o cadastro. <br><br> 4. Sistema o notifica que lhe foi enviado um e-mail para confirmar o cadastro.<br><br> 5. Confirmar o cadastro através do link no e-mail enviado.<br><br> 6. Sistema notifica a confirmação de criação de conta e o retorna para a pagina inicial.<br><br> 7. Fim do Caso de Uso | 
| Fluxo secundário | <b>Passo 3: Ator decide cancelar o cadastro.</b> <br><br> 1. Selecionar cancelar cadastro. <br><br> 2. Sistema notifica que o cadastro foi cancelado e o redireciona para a pagina inicial. <br><br> 3. Fim do Caso de Uso <br><br> <b>Passo 3: Ator deixa algum campo em branco ou não confirma que aceitas as Políticas de Uso.</b> <br><br> 1. Sistema o notifica que existem campos em branco ou que a confirmacao está pendente e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso <br><br> <b>Passo 3: Ator preenche algum campo com informacoes inválidas.</b> <br><br> 1. Sistema o notifica que existem campos com informacoes inválidas e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso |

## 2. Cadastrar-se na Plataforma como Contratado.

| Objetivo: | Este caso de uso tem como finalidade possibilitar o cadastro dos clientes da plataforma. |
| --------- | :-: |
| Requisitos: | Qualquer um pode se cadastrar |
| Atores: | Contratado |
| Pré-condições: | Estar na página inicial da plataforma |
| Fluxo principal: | 1. Selecionar a opção de cadastrar-se como Contratado. <br><br> 2. Preencher o formulário com e-mail, nome, nome de usuário, senha, confirmação de senha, idade e telefone, CPF e informações bancárias assim como a confirmação de que aceita as Políticas de Uso. <br><br> 3. Confirmar o cadastro. <br><br> 4. Sistema o notifica que será realizada uma análise de perfil e uma resposta sera enviada por e-mail <br><br> 5. É realizada uma análise de perfil e enviada a resposta por e-mail <br><br> 6. Confirmar o cadastro através do link no e-mail enviado.<br><br> 7. Sistema notifica a confirmação de criação de conta e o retorna para a pagina inicial.<br><br> 8. Fim do Caso de Uso | 
| Fluxo secundário | <b>Passo 3: Ator decide cancelar o cadastro.</b> <br><br> 1. Selecionar cancelar cadastro. <br><br> 2. Sistema notifica que o cadastro foi cancelado e o redireciona para a pagina inicial. <br><br> 3. Fim do Caso de Uso <br><br> <b>Passo 3: Ator deixa algum campo em branco ou não confirma que aceitas as Políticas de Uso.</b> <br><br> 1. Sistema o notifica que existem campos em branco ou que a confirmacao está pendente e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso <br><br> <b>Passo 3: Ator preenche algum campo com informacoes inválidas.</b> <br><br> 1. Sistema o notifica que existem campos com informacoes inválidas e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso <br><br> <b> Passo 5: A análise de perfil retorna uma resposta negativa </b> <br><br> 1. Sistema envia um e-mail notificando que o cadastro foi recusado. <br><br> 2. Fim do Caso de Uso|

## 3. Solicitar um serviço.

| Objetivo: | Este caso de uso tem como finalidade possibilitar a Solicitação de um serviço. |
| --------- | :-: |
| Requisitos: | Ser cadastrado na plataforma como Contratante |
| Atores: | Contratante |
| Pré-condições: | Estar na página inicial da plataforma |
| Fluxo principal: | 1. Pesquisar o serviço a ser solicitado. <br><br> 2. Escolher o contratado para o serviço. <br><br> 3. Clicar em contratar. <BR><BR> 4. Sistema notifica que foi enviado uma notificação para o contratado. <BR><BR> 5. Sistema notifica que o serviço foi aceito. <BR><BR> 6. O serviço é realizado pelo contratado. <BR><BR> 7. Realizar pagamento. 8. Fim do Caso de Uso. |
| Fluxo secundário | <b> Passo 2: Ator não encontra o serviço desejado.</b> <BR><BR> 1. Sistema notifica que não foram encontrados serviços deste tipo. <BR><BR> 2. Fim do Caso de Uso <BR><BR> <b> Passo 5: Contratado não aceita o serviço. </b><BR><BR> 1. Sistema notifica que o serviço não foi aceito <BR><BR> 2. Fim do Caso De Uso. <BR><BR> <b> Passo 6: O contratado não realiza o serviço. </b><BR><BR> 1. Registrar uma queixa <BR><BR> 2. Sistema avalia a queixa para possivel indenização. <BR><BR> 3. Fim do Caso de Uso.

## 4. Verificar propostas de serviço.

| Objetivo: | Este caso de uso tem como finalidade possibilitar a realização de um serviço. |
| --------- | :-: |
| Requisitos: | Ser cadastrado na plataforma como Contratado|
| Atores: | Contratado |
| Pré-condições: | Estar na página de contratado da plataforma |
| Fluxo principal: | 1. Verificar serviços disponiveis. <br><br> 2. Aceitar o serviço. <br><br> 3. Realizar o serviço. <BR><BR> 4. Sistema notifica que foi realizado o pagamento. <BR><BR> 5. Fim do Caso de Uso. |
| Fluxo secundário | <b> Passo 2: Ator não aceita o serviço.</b> <BR><BR> 1. Sistema notifica contratante que o serviço foi recuzado. <BR><BR> 2. Fim do Caso de Uso <BR><BR> <b> Passo 4: Contratante não realiza o pagamento. </b><BR><BR> 1. Sistema notifica que o pagamento não foi realizado a tempo e lista as possiveis medidas. <BR><BR> 2. Fim do Caso De Uso.