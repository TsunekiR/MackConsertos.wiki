# Especificação de caso de uso

## 1. Cadastrar-se na Plataforma como Contratante

| Objetivo: | Este caso de uso tem como finalidade possibilitar o cadastro dos clientes da plataforma. |
| --------- | :-: |
| Requisitos: | Qualquer um pode se cadastrar |
| Atores: | Contratante |
| Pré-condições: | Estar na página inicial da plataforma |
| Fluxo principal: | 1. Selecionar a opção de cadastrar-se como Contratante. 
<br><br> 2. Preencher o formulário com e-mail, nome, nome de usuário, senha, confirmação de senha, idade e telefone assim como a confirmação de que aceita as Políticas de Uso. <br><br> 3. Confirmar o cadastro. <br><br> 4. Sistema o notifica que lhe foi enviado um e-mail para confirmar o cadastro.<br><br> 5. Confirmar o cadastro através do link no e-mail enviado.<br><br> 6. Sistema notifica a confirmação de criação de conta e o retorna para a pagina inicial.<br><br> 7. Fim do Caso de Uso | 
| Fluxo secundário | <b>Passo 3: Ator decide cancelar o cadastro.</b> <br><br> 1. Selecionar cancelar cadastro. <br><br> 2. Sistema notifica que o cadastro foi cancelado e o redireciona para a pagina inicial. <br><br> 3. Fim do Caso de Uso <br><br> <b>Passo 3: Ator deixa algum campo em branco ou não confirma que aceitas as Políticas de Uso.</b> <br><br> 1. Sistema o notifica que existem campos em branco ou que a confirmacao está pendente e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso <br><br> <b>Passo 3: Ator preenche algum campo com informacoes inválidas.</b> <br><br> 1. Sistema o notifica que existem campos com informacoes inválidas e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso |

## 2. Cadastrar-se na Plataforma como Contratado.

| Objetivo: | Este caso de uso tem como finalidade possibilitar o cadastro dos clientes da plataforma. |
| --------- | :-: |
| Requisitos: | Qualquer um pode se cadastrar |
| Atores: | Contratado |
| Pré-condições: | Estar na página inicial da plataforma |
| Fluxo principal: | 1. Selecionar a opção de cadastrar-se como Contratado. <br><br> 2. Preencher o formulário com e-mail, nome, nome de usuário, senha, confirmação de senha, idade e telefone, CPF e informações bancárias assim como a confirmação de que aceita as Políticas de Uso. <br><br> 3. Confirmar o cadastro. <br><br> 4. Sistema o notifica que será realizada uma análise de perfil e uma resposta sera enviada por e-mail <br><br> 5. É realizada uma análise de perfil e enviada a resposta por e-mail <br><br> 6. Confirmar o cadastro através do link no e-mail enviado.<br><br> 7. Sistema notifica a confirmação de criação de conta e o retorna para a pagina inicial.<br><br> 8. Fim do Caso de Uso | 
| Fluxo secundário | <b>Passo 3: Ator decide cancelar o cadastro.</b> <br><br> 1. Selecionar cancelar cadastro. <br><br> 2. Sistema notifica que o cadastro foi cancelado e o redireciona para a pagina inicial. <br><br> 3. Fim do Caso de Uso <br><br> <b>Passo 3: Ator deixa algum campo em branco ou não confirma que aceitas as Políticas de Uso.</b> <br><br> 1. Sistema o notifica que existem campos em branco ou que a confirmacao está pendente e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso <br><br> <b>Passo 3: Ator preenche algum campo com informacoes inválidas.</b> <br><br> 1. Sistema o notifica que existem campos com informacoes inválidas e retorna para a tela de inscrição com os campos preenchidos. <br><br> 2. Fim do Caso de Uso <br><br> <b> Passo 5: A análise de perfil retorna uma resposta negativa </b> <br><br> 1. Sistema envia um e-mail notificando que o cadastro foi recusado. <br><br> 2. Fim do Caso de Uso|
