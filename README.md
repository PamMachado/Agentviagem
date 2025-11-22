**🌍 Agentviagem — Projeto do Desafio Azure Frontier Girls**

Bem-vinda ao repositório do Agentviagem, meu agente de viagens criado no Azure AI Foundry.
Aqui está toda a jornada — com prints, passos, tropeços, acertos e alguns momentos de “nem sei como cheguei aqui, mas deu certo”.

Este repositório contém todo o roteiro, conforme solicitado no desafio:

passos realizados

prints

agente configurado

workflow funcional

descrição clara do projeto

referências

e o toque pessoal de alguém que literalmente rezou pro deployment funcionar.

**✈️ Descrição do Projeto**

O Agentviagem é um agente de viagens criado no Azure AI Foundry com o objetivo de ajudar usuários a planejar viagens simples: sugerir destinos, criar roteiros, dar dicas e estimar custos.

Ele não fala sobre outros assuntos, apenas viagens.
E está integrado a um workflow no Logic Apps via HTTP POST, que realiza a ação funcional do projeto (processar informações da viagem e retornar um cálculo estimado de custo).

**🧭 Objetivo do Agente**

O objetivo é permitir que o usuário diga algo como:

“Quero uma viagem de 5 dias para Paris com foco em gastronomia”

E o agente responde com:

sugestões

roteiro

dicas

estimativa de orçamento

e dados processados pela ação no Logic Apps

**📌 Instruções Usadas no Agente**

Você é um Agente de Viagens. Sua função é ajudar usuários a planejar viagens, oferecendo sugestões de destinos, roteiros simples, dicas úteis e estimativas gerais de custo. Você faz perguntas para entender preferências do usuário e fornece recomendações personalizadas. Você não responde assuntos fora do tema de viagens.

**📸 Screenshots da Jornada**

### **Screen 1 — Começando do zero: criando meu Resource Group**

<img width="931" height="612" alt="1_Create RGroup" src="https://github.com/user-attachments/assets/03ce5f62-f39f-4830-89fc-64a6456cf898" />

<img width="932" height="613" alt="2_Create RGroup" src="https://github.com/user-attachments/assets/e2529f5b-f2d2-4776-bd83-8cbd2dfeaa5c" />

### Screen 2 — Criando o Resourse Group 
<img width="935" height="609" alt="3_RGroupCreated" src="https://github.com/user-attachments/assets/46a27760-0891-4a3b-b9f3-20b9f2dab11c" />

### Screen 4 — Foundry Resource apareceu! Nenhuma ideia de como eu cheguei ai.
<img width="934" height="660" alt="4_naosei" src="https://github.com/user-attachments/assets/b61e5abe-7a8f-4d18-a200-a26da8ff124e" />

### Screen 5 — Começando o deploy do modelo — mandando energias positivas
<img width="934" height="668" alt="5_nenhumaideia " src="https://github.com/user-attachments/assets/7a47fdfa-e389-4ed9-a2b2-00e5323dbb2c" />

<img width="932" height="661" alt="6_tentandodeploy" src="https://github.com/user-attachments/assets/9664ca06-567a-429c-b712-10b6783993eb" />

### Screen 6 — Escolhendo o modelo: GPT-4o-mini

<img width="920" height="663" alt="7_choosingmodel" src="https://github.com/user-attachments/assets/f5ce4d1c-c294-41bb-ad62-3c17455526c8" />

### Screen 7 — Configurações do deploy — já na base da oração

<img width="931" height="626" alt="8_oremos" src="https://github.com/user-attachments/assets/7aafa5e7-1fe7-4587-aaf9-0c650cb3547a" />

<img width="928" height="667" alt="9_Deploy" src="https://github.com/user-attachments/assets/908eb7f6-f246-40b5-aedd-2e4831f639ae" />

<img width="927" height="668" alt="10_sofuncstandard10" src="https://github.com/user-attachments/assets/8c0890cd-af25-4051-8985-ac9221265652" />

### Screen 8 — DEU CERTO!!! Deployment finalmente pronto. Hora de abrir o playground.

<img width="927" height="657" alt="11_playground-praquem" src="https://github.com/user-attachments/assets/f675e957-1458-4c13-a6d7-8dac4cb72cf1" />

### Screen 9 — Playground, pra quem?

<img width="927" height="745" alt="13_testando playground" src="https://github.com/user-attachments/assets/90a4acc3-2f14-4191-b520-fa61909f208b" />

### Screen 10 — Testando o playground (sistema, descrição e mais teste:

<img width="917" height="744" alt="11a_sucessoplayground" src="https://github.com/user-attachments/assets/cf5025b6-e798-402f-a3c5-b3d63243c696" />

<img width="928" height="664" alt="12_system" src="https://github.com/user-attachments/assets/95e01902-bdc0-417a-ad54-9515d60f8b9e" />

### Screen 11 — Criando e configurando o Agente de Viagem

<img width="935" height="668" alt="14_new-agent" src="https://github.com/user-attachments/assets/c3ceced9-d6c1-488f-9883-9ff1931f26a0" />

### Screen 12 — Primeiro teste do agente — ele entendeu!!!

<img width="1431" height="856" alt="15_testagent1" src="https://github.com/user-attachments/assets/2812a807-c29a-463b-b53e-f6efbf86afe6" />

### Screen 13 — Segundo teste do agente só pra ter certeza

<img width="1432" height="864" alt="16_testagent2" src="https://github.com/user-attachments/assets/ec6f0295-b7b7-4451-8fbc-bf0745232a23" />


### Screen 14 — Criando a ação no Logic App: coragem pra clicar em Next

<img width="1438" height="864" alt="17_azurelogicapps" src="https://github.com/user-attachments/assets/6284814a-bb7a-4d95-9e08-670187abf889" />


### Screen 15 — Configurando o endpoint POST (porque o GPT mandou)

<img width="926" height="745" alt="App logic action POST" src="https://github.com/user-attachments/assets/f787469b-c5d2-4c26-aea7-e71681c04c83" />


### Screen 16 — Schema do Logic App — aquela tela que dá medo mas a gente ignora (codigo já gerado pelo Azure)
<img width="1436" height="855" alt="schema logic app action " src="https://github.com/user-attachments/assets/07ce5a0a-98e0-453a-aede-eb9c3c2e3b6f" />


### Screen 17 — Adicionando a Logic Action ao agente — quase lá

<img width="928" height="748" alt="add logic action " src="https://github.com/user-attachments/assets/6a398274-32ce-4ec5-9108-a18096cb4e38" />

<img width="1440" height="851" alt="Add logic action resource " src="https://github.com/user-attachments/assets/f94c2fda-a582-4d55-80f7-f627b0a62214" />


### Screen 20 — AGENTE FUNCIONADO!!! Aplausos imaginários por favor 👏

<img width="1440" height="856" alt="agente criado " src="https://github.com/user-attachments/assets/278059cc-3108-46ef-8b95-843274855277" />


**O Logic App recebe:**

{
  "destino": "string",
  "dias": 5,
  "estiloViagem": "string"
}


E retorna:

{
  "mensagem": "Viagem registrada com sucesso!",
  "destino": "...",
  "dias": ...
}


Pronto: requisito da ação funcional cumprido 💪

**📂 Estrutura Recomendada do Repositório**
/agentviagem
  |-- README.md
  |-- /screens
  |     |-- screen1.png
  |     |-- screen2.png
  |     ...
  |-- workflow.json (opcional)
  |-- agent-config.txt (opcional)
  |-- tutorial.pdf (opcional)

**🔗 Referências Utilizadas**

Azure AI Foundry

Azure Logic Apps

Azure Resource Groups

Chat Playground

Documentação do Azure sobre Agents

**🎉 Conclusão**

O Agentviagem está funcional, testado e integrado ao Logic Apps.
Atende todos os requisitos do desafio e ainda carrega meu toque pessoal — cada passo, cada tela que não aparecia, cada clique acompanhado de uma pequena oração.

E como sou claramente muito famosa 😌, preferi manter este repositório sem vídeos ou aparições especiais.
Só o agente brilhando mesmo — ele merece.
