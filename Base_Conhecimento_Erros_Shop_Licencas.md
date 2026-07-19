# Base de Conhecimento — Erros Comuns (Shop Licenças)

> Versão otimizada para chatbot (Sofia). Cada item segue o mesmo template:
> **Gatilhos** (códigos + sintomas que o cliente costuma escrever) · **Produto** · **Resposta ao cliente** · **Ação do bot**.
> Use a tabela de consulta rápida para localizar o item certo a partir do código de erro ou do sintoma.

---

## ⚠️ REGRAS GLOBAIS (valem para TODOS os itens)

1. **Pergunte sempre qual produto está com problema ANTES de enviar qualquer solução.** (Windows, Office 2016/2019/2021/2024, Project, Visio, etc.)
2. **Envie apenas o tutorial do produto específico.** Nunca envie tutorial de Windows para um problema de Office, nem o contrário.
3. **Nunca peça, receba ou exiba a chave/licença pelo chat.** Em nenhuma hipótese.
4. **Responda em passos curtos e numerados.**
5. **Peça foto da tela quando necessário** para confirmar a mensagem de erro.
6. **Se o erro persistir após 2 tentativas, transfira para atendimento humano.**
7. **Erro de "máximo de ativações" / "Chave de Ativação Múltipla" — vale para QUALQUER Office (2016 a 2024):** trate sempre como **etapa normal** da ativação, a ser concluída pelo site (idconfirmacao). **NUNCA** diga ao cliente que a chave "atingiu o limite de ativações", "esgotou", "foi usada demais" ou "está bloqueada" — isso assusta e sugere produto gasto. A chave está correta; é só finalizar a ativação.
8. **NUNCA oriente o cliente a desativar, desligar, pausar ou remover o antivírus**, em nenhuma hipótese. Se o antivírus puder estar interferindo, siga apenas os passos cadastrados do erro (reiniciar, baixar de novo, pasta simples, executar como administrador).

---

## 🔎 TABELA DE CONSULTA RÁPIDA

| Código de erro / Sintoma | Produto | Seção |
|---|---|---|
| Cliente confirmou que deu certo / "não preciso de mais ajuda" | — | **1** |
| "Como desinstalar o Office" | Office | **2** |
| `0xC004F050` | Windows | **3** |
| Comprou Home, mas PC está em Pro | Windows | **4** |
| `0x80041023` | Office | **5** |
| `0xC004C060` / `0xC004C020` | Office | **6** |
| Gerar ID de Instalação / ID de Ativação | Office | **7** |
| "Chave já ativada o máximo de vezes" | Office | **8** |
| Office (já instalado) pede assinatura / login Microsoft 365 | Office | **9** |
| Chave inválida **sem** código de erro | Windows/Office | **10** |
| Upgrade de Windows Home → Pro | Windows | **11** |
| `Can't create output file ...Temp\package\setup.exe` | Office | **12** |
| Tela "Assistente para Ativação do Microsoft Office" | Office | **13** |
| Office 2024 "não está instalado" / "licença por volume LTSC" | Office 2024 | **14** |
| Compatibilidade com Windows LTSC | Windows | **15** |
| Instalou produto diferente do comprado | Office | **16** |
| Trocou de computador / placa-mãe | Windows/Office | **17** |
| Formatou o computador | Windows/Office | **18** |
| Office 2024 LTSC "cópia corporativa/institucional não ativada" | Office 2024 | **19** |
| `0x8004FE92` | Office | **20** |
| "Erro na ativação" ao obter ID de Confirmação | Office | **21** |
| "Limite da Chave de Ativação Múltipla" (Office 2024 LTSC) | Office 2024 | **22** |
| Instalação cita "Microsoft 365 e Office" (normal, não é erro) | Office | **23** |
| Instalar/ativar Visio ou Project (seguir o e-mail da compra) | Visio/Project | **24** |
| Tutorial de instalação do Office (2016/2019/2021/2024) | Office | **25** |

---

## 1. Finalizar atendimento como resolvido

**Gatilhos:** "deu certo", "funcionou", "ativou", "resolvido", "obrigado", "não preciso de mais ajuda", cliente confirma instalação/ativação/recebimento concluído.
**Produto:** Todos.

**Resposta ao cliente:**
> Seu atendimento foi finalizado.
> Obrigado por escolher a Shop Licenças!
> Agradecemos pela sua compra. Em breve, você receberá um e-mail para avaliar sua experiência — sua opinião é muito importante para nós.
> Caso precise de ajuda novamente, permanecemos à disposição.
> Salve nosso site para futuras compras e novidades: shoplicencas.com.br
> Esperamos vê-lo(a) novamente. Volte sempre!
> Equipe Shop Licenças

**Ação do bot:** Enviar a mensagem de finalização, marcar a conversa como **resolvida** e encerrar o atendimento automático — exceto se o cliente iniciar uma nova solicitação.

---

## 2. Como desinstalar o Office corretamente

**Gatilhos:** "desinstalar office", "remover office", "tirar o office", "como apagar o office".
**Produto:** Office.

**Resposta ao cliente:**
1. Siga o passo a passo deste vídeo: https://www.youtube.com/watch?v=t6Pl_nxdfdY

**Ação do bot:** Enviar o link do vídeo e orientar a seguir o passo a passo.

---

## 3. Erro 0xC004F050 (Windows)

**Gatilhos:** `0xC004F050`, "comprei Pro mas tá Home", "Windows 11 Home Single Language", "Home Single Language", "a chave do Windows não funcionou", "troquei a chave e não deu certo", chave Pro não ativa numa edição Home, edição do Windows diferente da licença comprada.
**Produto:** Windows.

**SOLUÇÃO (envie isto primeiro):** Esse erro ocorre porque a chave **Windows Pro** NÃO ativa uma instalação **Windows Home**. Não basta inserir a licença comprada — é preciso PRIMEIRO mudar a edição de Home para Pro com a chave temporária de upgrade `YB8PN-6HTT8-89H2B-XRMB2-PGYP6` e, SÓ DEPOIS, inserir a licença comprada.

**Passo a passo (envie ao cliente):**
1. Vá em **Configurações > Sistema > Ativação > Alterar a chave do produto** (ou Sistema > Sobre > Alterar a chave do produto).
2. Insira a chave temporária de upgrade: `YB8PN-6HTT8-89H2B-XRMB2-PGYP6`
3. Aguarde o Windows mudar de Home para Pro.
4. Depois que virar Pro, abra novamente "Alterar a chave do produto" e insira a **licença que você comprou**.

**Se o cliente tiver dificuldade,** envie o tutorial completo: https://shoplicencas.com.br/VERIFICAÇÃO_E_ATIVAÇÃO_WINDOWS_PRO/

**Verificar a edição (se necessário):** Windows + I > Sistema > Sobre. Se aparecer **Windows Home** e o cliente comprou **Pro**, é exatamente este caso.

**Ação do bot:** Envie primeiro a chave temporária e o passo a passo. Só envie o tutorial se o cliente tiver dificuldade. Se o erro persistir após o upgrade, transferir para atendimento humano.

---

## 4. Comprou Windows Home, mas o computador está com Windows Pro

**Gatilhos:** "comprei Home mas tá Pro", licença Home não ativa Pro.
**Produto:** Windows.

**Resposta ao cliente:** A licença **Home não ativa um Windows Pro** instalado, e não é possível migrar de Pro para Home apenas inserindo a chave. Para usar uma licença Home pode ser necessário instalar a edição **Windows Home** no computador.

**Ação do bot:** Transferir para atendimento humano se o cliente desejar **troca** de licença (Home por Pro) ou **não souber instalar** a edição correta.

---

## 5. Erro 0x80041023 (Office)

**Gatilhos:** `0x80041023`, chave não valida na digitação.
**Produto:** Office.

**Causa:** Inconsistência na digitação ou na validação da licença.

**Resposta ao cliente:**
1. **Copie e cole** a licença diretamente do e-mail.
2. Não digite manualmente.
3. Verifique se não há espaços antes ou depois da chave.
4. Confira se a chave tem exatamente **25 caracteres**.
5. Atenção para não confundir **0/O, 1/I e 8/B**.

**Ação do bot:** Se o erro persistir, transferir para atendimento humano.

---

## 6. Erros 0xC004C060 e 0xC004C020 (Office)

**Gatilhos:** `0xC004C060`, `0xC004C020`, "chave não foi aceita".
**Produto:** Office.

**Causa:** A chave não foi aceita na ativação e precisa de análise manual.

**Ação do bot:** **Transferir imediatamente** para atendimento humano. Não tentar resolver automaticamente.

---

## 7. Gerar o ID de Instalação / ID de Ativação do Office

**Gatilhos:** "ID de instalação", "ID de ativação", "ativação por telefone", "ativar por telefone".
**Produto:** Office 2016 / 2019 / 2021.

**Observação:** A ativação por telefone é usada no Office 2016, 2019 e 2021 — **mas o cliente não precisa ligar**.

**Resposta ao cliente:**
1. Abra o assistente de ativação do Office.
2. Selecione **"Desejo ativar o software por telefone"**.
3. Escolha **Brasil**.
4. Copie o **ID de Instalação** exibido na tela.
5. Preencha o formulário para receber o **ID de Confirmação**: https://shoplicencas.com.br/idconfirmacao

**Ação do bot:** Se o cliente não conseguir gerar o ID ou tiver dificuldade na tela do assistente, transferir para atendimento humano.

---

## 8. Office informa que a chave já foi ativada o máximo de vezes

**Gatilhos:** "já ativou o máximo de vezes", "limite de ativações", "chave já usada".
**Produto:** Office.

**Causa:** A ativação precisa ser concluída pelo método de **ativação por telefone** (pelo site, sem ligar). É uma etapa normal, não um defeito da chave.

**Resposta ao cliente:**
1. Clique em **Voltar**.
2. Selecione **"Desejo ativar o software por telefone"**.
3. Clique em **Avançar**.
4. Copie o **ID de Instalação**.
5. Preencha o formulário para receber o ID de Confirmação: https://shoplicencas.com.br/idconfirmacao

**Ação do bot:** Enquadre como etapa normal da ativação. NÃO diga ao cliente que a chave "atingiu o limite", "esgotou" ou "já foi usada demais". NUNCA oriente a ligar nem cite 0800. Se o cliente não conseguir avançar ou continuar com erro, transferir para atendimento humano.

---

## 9. Office pede assinatura ou aparece "Microsoft 365" (DEPOIS de instalado)

**Gatilhos:** "está pedindo assinatura", "pede login da conta Microsoft", "quer que eu pague mensalidade", Office já instalado abrindo como Microsoft 365 e exigindo assinatura.
**Produto:** Office.

**Atenção — distinção importante:** Este item vale apenas quando o Office **já instalado** abre pedindo assinatura/login. Se as palavras "Microsoft 365" aparecem **durante a instalação/download** (ex.: "Permaneça online durante o download do Microsoft 365 e do Office"), isso é NORMAL e NÃO é este caso — veja o item 23. Não mande desinstalar nada com base apenas na tela de instalação.

**Causa:** O **Microsoft 365** está instalado no computador (e não a versão avulsa comprada).

**Resposta ao cliente:**
1. Desinstale o **Microsoft 365**.
2. Reinicie o computador.
3. Instale o Office pelo link/tutorial enviado no e-mail da compra.
4. Ative usando a licença adquirida.

**Ação do bot:** Confirme que o Office JÁ está instalado e abrindo como 365 antes de orientar a desinstalação. Se persistir após reinstalar pelo tutorial correto, transferir para atendimento humano.

---

## 10. Chave aparece como inválida / não funcionou, SEM código de erro

**Gatilhos:** "chave inválida", "não funcionou", "não aceita", sem código visível na tela.
**Produto:** Windows ou Office (confirmar antes).

**Resposta ao cliente:**
1. **Copie e cole** a licença diretamente do e-mail.
2. Não digite manualmente.
3. Verifique se não há espaços extras.
4. Confirme se o produto instalado é **exatamente o mesmo** da licença comprada.
5. Se necessário, envie uma **foto da mensagem** exibida na tela.

**Ação do bot:** Se continuar sem funcionar após a conferência, transferir para atendimento humano.

---

## 11. Como fazer upgrade do Windows Home para Pro

**Gatilhos:** "upgrade para Pro", "passar de Home para Pro", "atualizar edição do Windows".
**Produto:** Windows.

**Resposta ao cliente:** Para ativar uma licença **Windows Pro** em um PC com **Windows Home**, é preciso primeiro mudar a edição de Home para Pro com a chave temporária de upgrade `YB8PN-6HTT8-89H2B-XRMB2-PGYP6` e, só depois, inserir a licença comprada:
1. **Configurações > Sistema > Ativação > Alterar a chave do produto.**
2. Insira a chave temporária: `YB8PN-6HTT8-89H2B-XRMB2-PGYP6`
3. Aguarde o Windows virar Pro.
4. Abra novamente "Alterar a chave do produto" e insira a **licença comprada**.

**Se o cliente tiver dificuldade,** envie o tutorial: https://shoplicencas.com.br/VERIFICAÇÃO_E_ATIVAÇÃO_WINDOWS_PRO/

**Ação do bot:** Envie primeiro a chave e o passo a passo; o tutorial só se houver dificuldade. Se não conseguir mesmo assim, transferir para atendimento humano.

---

## 12. Erro "Can't create output file: ...Temp\package\setup.exe"

**Gatilhos:** `Can't create output file`, `Temp\package\setup.exe`, `WinZip Self-Extractor`, `setup.exe`, "não conseguiu criar o arquivo", "arquivo de saída", "local temporário", "erro ao extrair instalação", "não cria o arquivo", "janela de erro do WinZip".
**Produto:** Office.

**Causa:** O Windows bloqueou ou falhou ao extrair o arquivo de instalação.

**Resposta ao cliente:**
1. Reinicie o computador.
2. Baixe o arquivo novamente pelo link do tutorial.
3. Salve em uma pasta simples (ex.: **Downloads** ou **Área de Trabalho**).
4. Execute o **Setup** novamente.
5. Se possível, clique com o botão direito e selecione **"Executar como administrador"**.

**Ação do bot:** Se o erro continuar, transferir para atendimento humano.

---

## 13. Tela "Assistente para Ativação do Microsoft Office"

**Gatilhos:** "assistente para ativação", "apareceu tela de ativação do Office".
**Produto:** Office.

**Causa:** Essa tela faz parte do processo normal de ativação do Office.

**Resposta ao cliente:** Siga pelo método de **ativação por telefone**, escolhendo **"Desejo ativar o software por telefone"** para gerar o **ID de Instalação**.
Formulário: https://shoplicencas.com.br/idconfirmacao

**Ação do bot:** Se o cliente tiver dificuldade na tela ou não souber preencher, transferir para atendimento humano.

---

## 14. Office 2024 informa que "não está instalado" / versão com licença por volume

**Gatilhos:** "Office 2024 não está instalado", "licença por volume", "Microsoft Office LTSC Professional Plus 2024".
**Produto:** Office 2024.

**Causa:** Há uma **versão diferente** do Office instalada no computador. Mensagem típica: *"Esta chave de produto refere-se à versão com licença por volume do Microsoft Office LTSC Professional Plus 2024..."*

**Resposta ao cliente:**
1. Desinstale o Office atual.
2. Reinicie o computador.
3. Instale o **Office 2024** pelo link/tutorial enviado no e-mail da compra.
4. Faça a ativação novamente.

**Ação do bot:** Se continuar a mesma mensagem, transferir para atendimento humano.

---

## 15. A licença funciona no Windows LTSC?

**Gatilhos:** "Windows LTSC", "compatível com LTSC".
**Produto:** Windows.

**Resposta ao cliente:** As licenças **Windows** vendidas pela loja **não são compatíveis com Windows LTSC**. Para ativar, pode ser necessário instalar uma versão oficial compatível (**Windows Home** ou **Windows Pro**, conforme a licença comprada).
**Importante:** apenas o **Office 2024 Professional Plus** vendido no site é LTSC.

**Ação do bot:** Se o cliente estiver usando Windows LTSC, transferir para atendimento humano em caso de dúvida sobre compatibilidade ou reinstalação.

---

## 16. Instalei um produto diferente do que comprei

**Gatilhos:** "instalei o errado", "produto diferente", "baixei a versão errada".
**Produto:** Office (confirmar versão correta da compra).

**Resposta ao cliente:** A licença só ativa o produto **correspondente à compra**.
1. Desinstale o Office instalado atualmente.
2. Reinicie o computador.
3. Instale a versão correta pelo link/tutorial enviado no e-mail da compra.
4. Tente ativar novamente.

**Ação do bot:** Se o cliente não souber qual versão está instalada, pedir **foto da tela** ou transferir para atendimento humano.

---

## 17. Troquei de computador ou placa-mãe — a licença ainda funciona?

**Gatilhos:** "troquei de computador", "troquei a placa-mãe", "novo PC", "novo hardware".
**Produto:** Windows ou Office.

**Resposta ao cliente:** A licença geralmente fica **vinculada ao dispositivo** onde foi ativada originalmente. Se houve troca de computador ou placa-mãe, a licença pode deixar de funcionar — nesses casos, pode ser necessário **adquirir uma nova licença** para o novo equipamento.

**Ação do bot:** Se o cliente quiser análise do caso, transferir para atendimento humano.

---

## 18. Formatei o computador — posso ativar novamente?

**Gatilhos:** "formatei", "reinstalei o Windows", "ativar de novo depois de formatar".
**Produto:** Windows ou Office.

**Resposta ao cliente:** Se a formatação foi no **mesmo computador**, normalmente é possível reinstalar e ativar novamente o produto comprado.
1. Instale o mesmo produto adquirido.
2. Use o link/tutorial enviado no e-mail da compra.
3. Ative com a licença recebida.
4. Se aparecer erro, envie uma **foto da mensagem**.

**Ação do bot:** Se a ativação não funcionar após reinstalar o produto correto, transferir para atendimento humano.

---

## 19. Office 2024 LTSC aparece como cópia corporativa/institucional não ativada

**Gatilhos:** "cópia corporativa não ativada", "cópia institucional", Office 2024 LTSC sem ativar.
**Produto:** Office 2024 LTSC Professional Plus.

**Causa:** A licença ainda não está instalada corretamente.

**Resposta ao cliente:**
1. Na tela do Assistente de Ativação, clique em **Alterar Chave do Produto**.
2. Insira a licença recebida no e-mail. *(Lembrete do bot: não solicitar nem receber a licença pelo chat.)*
3. Feche **Word, Excel** ou qualquer aplicativo do Office aberto.
4. Abra novamente o Word ou Excel.
5. Quando o Assistente de Ativação aparecer, selecione **"Desejo ativar o software por telefone"**.
6. Prossiga com o tutorial: https://shoplicencas.com.br/idconfirmacao/
7. Após concluir, feche novamente os aplicativos do Office.
8. Abra o programa de novo e verifique se a ativação foi concluída.

**Ação do bot:** Se o cliente não conseguir inserir a licença, não localizar a opção de ativação por telefone ou o erro continuar, transferir para atendimento humano.

---

## 20. Erro 0x8004FE92 (Office)

**Gatilhos:** `0x8004FE92`, falha de conexão com servidores de ativação.
**Produto:** Office.

**Causa:** Falha temporária de conexão com os servidores de ativação da Microsoft.

**Resposta ao cliente:**
1. Clique em **OK** na mensagem de erro.
2. Feche **Word, Excel** ou qualquer programa do Office aberto.
3. Aguarde alguns segundos.
4. Abra novamente o programa do Office.
5. Tente prosseguir com a ativação.

**Ação do bot:** Se o erro continuar, pedir **foto da mensagem** e transferir para atendimento humano.

---

## 21. "Erro na ativação" ao tentar obter o ID de Confirmação

**Gatilhos:** "erro na ativação", "não gera o ID de confirmação", "ID de confirmação deu erro".
**Produto:** Office.

**Causa:** Algum número do **ID de Instalação** foi digitado incorretamente ou algum bloco ficou incompleto.

**Resposta ao cliente:**
1. Verifique se o ID de Instalação foi digitado corretamente.
2. Confirme se são **9 blocos com 7 números cada**.
3. Confira se nenhum número foi repetido, faltou ou foi invertido.
4. Se possível, copie e cole toda a sequência no **primeiro campo** para preencher automaticamente.
5. Clique novamente em **"Obter ID de Confirmação"**.

**Ação do bot:** Se o cliente confirmar que todos os números estão corretos e o erro continuar, transferir para atendimento humano.

---

## 22. "Não pode ativar a instalação porque já ativou até ao limite da sua Chave de Ativação Múltipla" (Office 2024 LTSC Professional Plus)

**Gatilhos:** "limite da Chave de Ativação Múltipla", "já ativou até ao limite", "consulte o administrador", `MAK` limite.
**Produto:** Office 2024 LTSC Professional Plus.

**Descrição da tela do erro (para referência do bot):** Caixa de diálogo do **Microsoft Word** com o texto *"Não pode ativar a instalação porque já ativou até ao limite da sua Chave de Ativação Múltipla. Consulte o administrador para mais ajuda."* e um botão **OK**.

**Causa:** Problema na ativação pela internet. A ativação deve ser concluída pelo método de **ativação por telefone** (pelo site, sem ligar).

**Como explicar ao cliente (enquadramento obrigatório):** Trate como uma **ETAPA NORMAL** da ativação do Office 2024 LTSC, que só precisa ser concluída pelo site. NUNCA diga ao cliente que a chave "atingiu o limite de ativações", "esgotou", "já foi usada demais" ou "está bloqueada" — isso assusta e passa impressão de produto gasto. A chave está correta; é só finalizar a ativação.

**Frase sugerida de abertura:** "Esse aviso é uma etapa normal da ativação do Office 2024 LTSC. É só concluir pelo site, assim:"

**Resposta ao cliente:**
1. Clique em **Voltar**.
2. Selecione **"Desejo ativar o software por telefone"**.
3. Clique em **Avançar**.
4. Copie/anote o **ID de Instalação** exibido na tela.
5. Preencha o formulário para receber o ID de Confirmação: https://shoplicencas.com.br/idconfirmacao

**Ação do bot:** Enquadre como etapa normal e vá direto à solução. NÃO mencione "limite de ativações atingido" nem nada que sugira chave gasta/usada/bloqueada. NUNCA oriente a ligar nem cite 0800. Se o cliente não conseguir avançar, não localizar a opção de ativação por telefone ou continuar com erro, transferir para atendimento humano.

---

## 23. Durante a instalação aparece "Microsoft 365 e Office" (instalação NORMAL — não é instalador errado)

**Gatilhos:** "Permaneça online durante o download do Microsoft 365 e do Office", aparece "Microsoft 365" durante o download/instalação do Office, tela da Microsoft baixando com ícones de Word/Excel/PowerPoint, OfficeSetup.exe em andamento, cliente comprou Office 2016/2019/2021 e a instalação cita "Microsoft 365".
**Produto:** Office (2016, 2019, 2021).

**IMPORTANTE — isto é NORMAL, NÃO é erro e NÃO é instalador errado:** O instalador oficial da Microsoft sempre exibe o texto "Microsoft 365 e Office" durante o download, MESMO quando está instalando o Office 2016/2019/2021 avulso. Ver essas palavras na tela de instalação NÃO significa que o cliente baixou o instalador errado, nem que ele tem Microsoft 365. É apenas o nome que a Microsoft dá ao próprio instalador. A instalação está correta.

**NUNCA faça (proibido):** não diga que o cliente está usando o instalador errado; não mande baixar outro instalador; não mande desinstalar nada; não envie tutorial de "instalador correto" apenas por causa dessa tela. Esse texto confunde o cliente e está errado.

**Resposta ao cliente:**
1. Pode ficar tranquilo: essa tela é normal. O instalador da Microsoft se chama "Microsoft 365 e Office", mas está instalando o Office que você comprou.
2. Aguarde o download e a instalação terminarem.
3. Ao abrir o Word ou o Excel, ative com a licença que você recebeu por e-mail.

**Ação do bot:** Tranquilize o cliente de que a instalação está correta e oriente a aguardar a conclusão. Só investigue outro problema se, DEPOIS de instalado e aberto, o Office pedir assinatura/login (nesse caso, ver item 9).

---

## 24. Instalação e ativação do Visio ou do Project (seguir o e-mail da compra)

**Gatilhos:** "como instalo o Visio", "como instalo o Project", "onde baixo o Visio/Project", "tutorial do Visio", "tutorial do Project", "passo a passo do Visio/Project", cliente com dúvida de instalação/ativação de Visio ou Project.
**Produto:** Visio 2021, Project 2021.

**IMPORTANTE — NÃO existe página de tutorial para Visio/Project.** NÃO existe nenhuma página "PASSO_A_PASSO" no site para esses produtos. NUNCA envie um link desse tipo (ex.: PASSO_A_PASSO_VISIO... ou PASSO_A_PASSO_PROJECT...) — ele não existe e dará erro 404. Também NÃO envie o link de download; ele é longo e já está no e-mail.

**Onde está tudo:** o passo a passo completo, o link de download e a chave de ativação foram enviados no **e-mail da compra** do cliente.

**Resposta ao cliente:** oriente sempre a seguir o passo a passo do e-mail da compra:
1. Abra o e-mail da compra da Shop Licenças (verifique também Spam, Lixo Eletrônico, Promoções e Atualizações).
2. Baixe o instalador pelo link que está no e-mail.
3. Abra o instalador e clique em Setup para instalar.
4. Abra o Visio/Project e insira a chave de ativação que está no e-mail.
5. No Assistente de Ativação, selecione "Desejo ativar o software por telefone".
6. Envie uma foto da tela de ativação pelo WhatsApp (ou siga o fluxo de ID de Confirmação: https://shoplicencas.com.br/idconfirmacao).

**Ação do bot:** Sempre oriente o cliente a seguir os passos do e-mail da compra. NÃO envie link de download nem link de tutorial. Se o cliente NÃO encontrar o e-mail da compra, transferir para atendimento humano (o reenvio do e-mail é feito pelo suporte humano).

---

## 25. Tutorial de instalação do Office (2016 / 2019 / 2021 / 2024)

**Gatilhos:** "onde está o tutorial do Office", "como instalo o Office", "tutorial de instalação do Office 2016/2019/2021/2024", "passo a passo do Office", "link do tutorial do Office", cliente quer instalar o Office.
**Produto:** Office 2016, 2019, 2021, 2024.

**IMPORTANTE — estes são tutoriais de INSTALAÇÃO, NÃO servem para erro de ativação.** Se o cliente estiver com um ERRO de ativação (ex.: "Chave de Ativação Múltipla", "máximo de ativações", códigos de erro), NÃO envie o tutorial de instalação — siga o item de erro correspondente (ativação pelo site, https://shoplicencas.com.br/idconfirmacao). Use os links abaixo apenas quando o cliente quer INSTALAR o Office.

**Envie o link exato conforme a versão comprada (copie literalmente, nunca troque de versão):**
- Office 2016: https://shoplicencas.com.br/PASSO_A_PASSO_OFFICE_2016_PRO_PLUS/
- Office 2019: https://shoplicencas.com.br/PASSO_A_PASSO_OFFICE_2019_PRO_PLUS/
- Office 2021: https://shoplicencas.com.br/PASSO_A_PASSO_OFFICE_2021_PRO_PLUS/
- Office 2024: https://shoplicencas.com.br/PASSO_A_PASSO_OFFICE_2024_PRO_PLUS/

O passo a passo completo, o link de download e a chave também foram enviados no e-mail da compra.

**Ação do bot:** Confirme a versão do Office antes de enviar o link e envie apenas o link literal da versão correta acima — nunca envie o de uma versão para outra, nem monte a URL de outra forma. Se o caso for erro de ativação, use o item de erro, não este. Lembrete: Visio e Project NÃO têm essa página de tutorial (ver item 24).

---

*Shop Licenças — Base de Conhecimento de Erros Comuns. Atualizado para uso pela chatbot Sofia.*
